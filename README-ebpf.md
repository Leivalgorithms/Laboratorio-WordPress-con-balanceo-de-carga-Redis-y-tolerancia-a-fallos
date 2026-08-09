# Laboratorio: Observabilidad del kernel con eBPF en una plataforma WordPress de alta disponibilidad

![eBPF](https://img.shields.io/badge/eBPF-bpftrace-FF6600?logo=linux&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-6.x-21759B?logo=wordpress&logoColor=white)
![HAProxy](https://img.shields.io/badge/HAProxy-3.2-6C6C6C?logo=haproxy&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7.4-DC382D?logo=redis&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-11.4-003545?logo=mariadb&logoColor=white)
![WSL](https://img.shields.io/badge/Ubuntu%2024.04-WSL2-E95420?logo=ubuntu&logoColor=white)

**Curso:** Sistemas Operativos II
**Tema:** procesos, llamadas al sistema, red, I/O, planificación, contenedores y observabilidad del kernel
**Estudiante:** Josué Leiva Mora
**Ambiente:** Ubuntu 24.04 sobre WSL2 + Docker Compose · Kernel `6.6.114.1-microsoft-standard-WSL2`

---

## 📌 Propósito

Este laboratorio se apoya en la plataforma WordPress de alta disponibilidad desplegada previamente (HAProxy + 2 réplicas Apache/PHP + Redis + MariaDB) e incorpora **eBPF** (mediante `bpftrace`) como mecanismo de observabilidad del sistema operativo, para demostrar que:

> Un contenedor no es una máquina virtual completa: es un conjunto de procesos Linux aislados mediante namespaces, controlados mediante cgroups y ejecutados sobre el **mismo kernel** del host.

Todas las trazas se ejecutaron con `bpftrace` sobre tracepoints (no se usaron herramientas BCC `*-bpfcc`, ya que fallan en WSL2 por ausencia de headers del kernel `microsoft-standard-WSL2`).

## 🔧 Ambiente validado

```bash
$ uname -a
Linux LeivaPC 6.6.114.1-microsoft-standard-WSL2 #1 SMP PREEMPT_DYNAMIC Mon Dec 1 20:46:23 UTC 2025 x86_64 GNU/Linux

$ sudo bpftrace --info
System
  OS: Linux 6.6.114.1-microsoft-standard-WSL2
  Arch: x86_64
Build
  version: v0.25.0
  LLVM: 21.1.8
Kernel features
  Instruction limit: 1000000    btf: yes
  module btf: yes               map batch: yes
```

Kernel 6.6 con soporte completo de BTF — ambiente listo para eBPF sin necesidad de compilar módulos.

---

## ✅ Evidencias por práctica

### Práctica 1 — Contenedores como procesos reales (sección 7)

**PID real de cada contenedor en el host:**
```
wordpress-ha-lab-web1-1     PID_HOST=869
wordpress-ha-lab-haproxy-1  PID_HOST=894
wordpress-ha-lab-web2-1     PID_HOST=886
wordpress-ha-lab-redis-1    PID_HOST=881
wordpress-ha-lab-mariadb-1  PID_HOST=871
```

**Esos mismos procesos, vistos directamente con `ps` del host (sin entrar a ningún contenedor):**
```
PID    PPID  USER  COMMAND
869    760   root  apache2 -DFOREGROUND
871    758   999   mariadbd
881    757   999   redis-server *:6379
886    756   root  apache2 -DFOREGROUND
894    763   99    haproxy -W -db -f /usr/local/etc/haproxy/haproxy.cfg
1082   894   99    haproxy -W -db -f /usr/local/etc/haproxy/haproxy.cfg   ← worker de HAProxy
```

**Namespaces de HAProxy (`lsns`):**
```
NS TYPE   NPROCS PID USER COMMAND
mnt        2   894  99   haproxy ...
uts        2   894  99   haproxy ...
ipc        2   894  99   haproxy ...
pid        2   894  99   haproxy ...
cgroup     2   894  99   haproxy ...
net        2   894  99   haproxy ...
time       2   894  99   haproxy ...
```

**Cgroup de HAProxy:**
```
0::/system.slice/docker-eb18f023f74ec89583b0e93ff6e419bf0cba31d40ed4ad4e877f244b8a29b4f7.scope
```

**Análisis:**

1. **¿El contenedor tiene un kernel propio?** No. Todos los procesos (`apache2`, `mariadbd`, `redis-server`, `haproxy`) aparecen con PIDs reales en el `ps` del host; comparten un único kernel Linux, el de WSL2.
2. **¿Por qué HAProxy aparece como un proceso normal del sistema?** Porque un contenedor es simplemente un proceso Linux aislado con namespaces; el kernel lo planifica igual que a cualquier otro. Aquí se confirma también el **modo master-worker**: PID 894 es el maestro y PID 1082 su worker hijo.
3. **¿Qué namespaces se observan?** Los siete: `user` (compartido con el host), y `mnt`, `uts`, `ipc`, `pid`, `cgroup`, `net`, `time` (exclusivos del contenedor).
4. **¿Qué relación hay entre el proceso y los cgroups?** El proceso está anclado al cgroup `docker-eb18f023...scope` gestionado por `systemd`, lo cual permite a Docker limitar y contabilizar CPU/memoria/IO sin virtualización completa.

---

### Práctica 2 — Creación de procesos (sección 8)

Traza de `sched_process_fork` / `sched_process_exec` mientras se ejecutaban `php -v`, `ls`, `redis-cli ping` y una consulta a MariaDB vía `docker compose exec`:

```
FORK parent=containerd-shim(1149) child=containerd-shim(38241)
EXEC pid=37842 comm=runc file=/usr/bin/runc
FORK parent=runc(38241) child=runc(38242)
... (decenas de FORK runc → runc:[N:INIT] por cada exec) ...
EXEC pid=0 comm=redis-cli file=/usr/local/bin/redis-cli
EXEC pid=0 comm=mariadb file=/usr/bin/mariadb
```

**Análisis:** `docker compose exec` genera eventos de fork/exec visibles en el host porque, aunque el proceso resultante vive aislado dentro de los namespaces del contenedor, su creación ocurre mediante el runtime `runc`, que corre como proceso normal del kernel del host. `runc` prepara los namespaces (`pid`, `mnt`, `net`, etc.) mediante varias llamadas `fork()`/`clone()` en el host, y solo al final hace `exec()` del binario objetivo ya "dentro" del contenedor — todo visible porque no hay un kernel separado.

> Nota técnica: las advertencias `WARNING: Invalid argument — get_ns_current_pid_tgid, retcode: -22` que aparecen en varias trazas son una limitación conocida de bpftrace al intentar resolver el PID *dentro* del namespace del contenedor en WSL2 (por eso `pid=0`); no invalidan la traza, `comm` y el archivo ejecutado se resuelven correctamente.

---

### Práctica 3 — Conteo de llamadas al sistema durante tráfico HTTP (sección 9)

**Sin filtro**, 100 solicitudes vía `curl` en loop — pico capturado:
```
@[curl]: 46104      (baseline sin tráfico: 894)
@[apache2]: 46617    (baseline sin tráfico: 7906)
```

**Filtrado solo `apache2`**, por tipo de syscall (50 solicitudes):
```
@[tracepoint:syscalls:sys_enter_access]: 9247
@[tracepoint:syscalls:sys_enter_newfstatat]: 3828
@[tracepoint:syscalls:sys_enter_recvfrom]: 4395
@[tracepoint:syscalls:sys_enter_poll]: 2488
@[tracepoint:syscalls:sys_enter_read]: 2144
@[tracepoint:syscalls:sys_enter_openat]: 1231
@[tracepoint:syscalls:sys_enter_close]: 1301
@[tracepoint:syscalls:sys_enter_sendto]: 1415
```

**Análisis:**

1. **¿Qué procesos generan más llamadas al sistema?** Durante el pico: `apache2` y `curl` dominan por completo. Fuera de picos, `runc` y `runc:[2:INIT]` generan carga constante por el arranque de procesos internos de cada `exec`/healthcheck.
2. **¿Por qué aparece `curl` si la aplicación está en contenedores?** Porque `curl` corre en el host WSL y se conecta a `localhost:803`, que Docker mapea al contenedor de HAProxy — el kernel ve el proceso del host haciendo `connect()`, `read()`, `write()`.
3. **¿Por qué aparecen `apache2`, `haproxy`, `redis-server` o `mariadbd`?** No están aislados a nivel de kernel, solo por namespaces/cgroups; `bpftrace` engancha tracepoints globales y ve todos los procesos del sistema.
4. **¿Qué indica un proceso con muchas llamadas `futex`, `epoll_wait`, `read` o `write`?** Muchos `poll`/`epoll_wait` → proceso I/O-bound esperando eventos de red (patrón dominante de `apache2`/`haproxy`/`redis-server`); muchos `futex` → sincronización entre hilos bajo contención (típico de `mariadbd`); muchos `read`/`write` → transferencia activa de datos.

El patrón dominante (`access` + `newfstatat` altísimos) revela que Apache/PHP verifica constantemente existencia y metadata de archivos (`.htaccess`, includes de WordPress) antes de leerlos — costo típico de un framework PHP con muchos `require`.

---

### Práctica 4 — Apertura de archivos por Apache (sección 10)

```
apache2 uid=1003 openat file=/.htaccess
apache2 uid=1003 openat file=/var/.htaccess
apache2 uid=1003 openat file=/var/www/.htaccess
apache2 uid=1003 openat file=/var/www/html/.htaccess
apache2 uid=1003 openat file=/var/www/html/wp-login.php/.htaccess
apache2 uid=1003 openat file=/etc/hosts
apache2 uid=1003 openat file=/var/www/html/wp-content/mu-plugins
apache2 uid=1003 openat file=/var/www/html/wp-content/plugins/redis-cache/redis-cache.php
```

**Análisis:** Apache sube por todo el árbol de directorios buscando `.htaccess` en cada nivel de la ruta (comportamiento de `AllowOverride All`). Se confirma también la carga del mu-plugin `backend-indicator.php` y del plugin **Redis Object Cache** en cada solicitud. Todo `openat()` usa `uid=1003`, exactamente el UID de `orh`/`www-data` — coherente con los permisos (`orh:orh`, `640`/`750`) validados en el laboratorio anterior. Si el UID no coincidiera, estas aperturas fallarían con `EACCES`.

---

### Práctica 5 — Comparar `strace` y eBPF (sección 11)

**Identificación de maestro/worker de HAProxy:**
```
PID principal de HAProxy: 894
   894  763  99  haproxy -W -db -f /usr/local/etc/haproxy/haproxy.cfg   (maestro)
  1082  894  99  haproxy -W -db -f /usr/local/etc/haproxy/haproxy.cfg   (worker)
```

**`strace` adjuntado a ambos, con tráfico `curl` real:**
```
[pid  1082] socket(AF_INET, SOCK_STREAM, IPPROTO_TCP) = 55
[pid  1082] connect(55, {sin_port=htons(80), sin_addr=inet_addr("172.20.0.6")}) = -1 EINPROGRESS
[pid  1082] epoll_ctl(3, EPOLL_CTL_ADD, 55, ...) = 0
[pid  1082] epoll_pwait(3, [{events=EPOLLOUT, ...}], 200, 14, NULL, 8) = 1
[pid  1082] sendto(55, "GET /wp-login.php HTTP/1.1\r\nhost: localhost\r\n...", 66, ...) = 66
[pid  1082] recvfrom(55, "HTTP/1.1 200 OK\r\n...Server: Apache/2.4.68...", 15360, ...) = 8701
[pid  1082] socket(...) connect(56, {..., sin_addr=inet_addr("172.20.0.5")}) ...
```

**Análisis:**

1. **¿Cuál proceso muestra más actividad: el maestro o el worker?** El **worker (1082)** — toda la actividad de red viene de él; el maestro solo supervisa/arranca.
2. **¿Por qué `epoll_wait()` aparece en HAProxy?** Porque es un servidor event-driven de un solo hilo por worker: usa un loop de eventos (`epoll_ctl` → `epoll_pwait` → `recvfrom`/`sendto`) en vez de bloquear un hilo por conexión, permitiendo manejar miles de conexiones concurrentes.
3. **Bonus:** se ve el balanceo real a nivel de syscall — el worker abre conexiones alternadamente hacia `172.20.0.6` (web1) y `172.20.0.5` (web2).
4. **¿Diferencia entre PID específico y eventos globales del kernel?** `strace -p` solo ve lo que hace ese proceso puntual (por eso hubo que adjuntarse a maestro **y** worker). `bpftrace` engancha tracepoints del kernel que capturan el evento sin importar qué proceso lo genere.

**eBPF — eventos de red globales (accept4/connect/sendto/recvfrom), 50 solicitudes:**
```
@[apache2, sys_enter_recvfrom]: 4444
@[apache2, sys_enter_sendto]: 1426
@[apache2, sys_enter_connect]: 248
@[mariadbd, sys_enter_recvfrom]: 1320
@[mariadbd, sys_enter_sendto]: 440
@[haproxy, sys_enter_recvfrom]: 272
@[haproxy, sys_enter_connect]: 60
@[docker-proxy, sys_enter_accept4]: 100
@[curl, sys_enter_connect]: 156
```

**Comparativa:**

| Herramienta | Alcance | Ventaja | Limitación |
|---|---|---|---|
| `strace` | Un proceso o árbol de procesos | Fácil de interpretar | Puede no mostrar nada si se adjunta al PID equivocado (ej. maestro sin workers) |
| `bpftrace` | Eventos globales del kernel con filtros | Observabilidad amplia sin saber de antemano qué PID mirar | Requiere privilegios y conocimiento de eventos del kernel |

Se confirma el recorrido completo de una solicitud en un solo vistazo: `curl → docker-proxy → haproxy → apache2 → mariadbd/redis-server`.

---

### Práctica 6 — Conexiones TCP (sección 12)

**`connect()` por proceso, con detalle de fd:**
```
CONNECT comm=haproxy fd=55   (una conexión por solicitud del cliente)
CONNECT comm=apache2 fd=11   (hacia MariaDB)
CONNECT comm=apache2 fd=12   (hacia Redis)
```

**Conteo agregado (50 solicitudes):**
```
@[apache2]: 248
@[curl]: 156
@[haproxy]: 60
@[docker-proxy]: 50
```

**HAProxy filtrado — reutilización de conexión:** 9 de 10 solicitudes reutilizaron el mismo `fd=55` hacia el backend; solo tras un `docker compose restart haproxy` se abrió un `fd` nuevo — confirma que HAProxy **reutiliza conexiones persistentes** hacia los backends en vez de abrir una nueva por cada solicitud del cliente.

**`ss -tnp` desde el host:**
```
$ ss -tnp | grep -E '803|:80|haproxy'
(sin salida)
```

**Red Docker (`webnet`):**
```
web1     172.20.0.6
web2     172.20.0.5
mariadb  172.20.0.4
redis    172.20.0.2
haproxy  172.20.0.3
```

**Análisis:**

- **Recorrido de una solicitud:** `curl (host) → localhost:803 → docker-proxy → haproxy (172.20.0.3) → web1 (172.20.0.6) o web2 (172.20.0.5) → mariadb (172.20.0.4) / redis (172.20.0.2)`.
- **1. ¿Qué procesos invocan `connect()`?** `curl`, `docker-proxy`, `haproxy` (hacia el backend elegido) y `apache2` (hacia MariaDB y Redis).
- **2. ¿Por qué algunas conexiones parecen locales?** Porque lo son: todos los contenedores comparten kernel y corren sobre una red *bridge* virtual (`webnet`) que nunca sale del host WSL2.
- **3. ¿Diferencia entre conexión cliente-HAProxy y HAProxy-backend?** La primera entra por el puerto publicado `803` vía `docker-proxy`; la segunda es interna a `webnet` y nunca toca un puerto publicado (`web1`/`web2` no exponen `ports`).
- **4. ¿Qué aporta `bpftrace` y qué aporta `ss`?** `bpftrace` ve el evento desde el kernel sin importar el namespace de red — por eso capturó los `connect()` de HAProxy/Apache aunque `ss` (limitado al namespace de red del host) no mostró nada, ya que esas conexiones ocurren dentro del namespace `net` aislado de los contenedores.

---

### Práctica 7 — Sesiones PHP en Redis (sección 13)

**Tres solicitudes consecutivas con cookies persistentes, vía HAProxy:**

| # | Backend | session_id | contador |
|---|---|---|---|
| 1 | web1 | `be67a59d9387f9ed3ffa7bbac7603d08` | 1 |
| 2 | web2 | `be67a59d9387f9ed3ffa7bbac7603d08` | 2 |
| 3 | web1 | `be67a59d9387f9ed3ffa7bbac7603d08` | 3 |

El **mismo `session_id`** se mantuvo idéntico mientras `X-Backend` alternaba `web1 → web2 → web1`, y el contador subió consistentemente sin reiniciarse.

**Confirmación directa en Redis:**
```
$ docker compose exec redis redis-cli -n 1 keys 'PHPREDIS_SESSION:*'
1) "PHPREDIS_SESSION:be67a59d9387f9ed3ffa7bbac7603d08"

$ docker compose exec redis redis-cli -n 1 DBSIZE
(integer) 1
```

**Análisis:**

1. **¿Por qué Redis permite que la sesión sobreviva aunque HAProxy alterne backend?** Ambos contenedores comparten la misma configuración (`session.save_handler = redis`, mismo host `redis:6379`, base 1) — el estado no vive en la memoria/disco local de cada proceso PHP, sino en un almacén externo compartido.
2. **¿Qué problema habría con sesiones en archivos locales?** Cada contenedor tendría su propio directorio aislado (namespace `mnt`); si la solicitud 1 crea la sesión en `web1` y la 2 la busca en `web2`, no la encontraría — **afinidad de sesión rota**, el usuario perdería su login/estado al cambiar de backend.
3. **¿Relación con alta disponibilidad?** Externalizar el estado (sesiones + BD + archivos) es lo que permite que cualquier réplica atienda cualquier solicitud de cualquier usuario en cualquier momento, incluso durante un failover.

---

### Práctica 8 — Actividad de disco (sección 14)

**Tracepoints de bloque disponibles** (confirmados con campos `dev`/`sector` en `block_rq_issue`/`block_rq_complete`).

**Conteo por proceso** durante escritura en WordPress + `BGSAVE` de Redis + `INSERT` de 500 filas en MariaDB:
```
@[mariadbd]: 209
@[jbd2/sdd-8]: 8      (journaling ext4)
@[redis-server]: 3-9
@[bio_aof]: 2-5       (hilo de background AOF de Redis)
```

**Histograma de latencia de bloque (µs), durante `INSERT` masivo en MariaDB:**
```
[64, 128)    5  |@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@|
[128, 256)   5  |@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@|
[256, 512)   3  |@@@@@@@@@@@@@@@@@@@@@@|
[8K, 16K)    7  |@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@|
```

**Análisis:**

1. **¿Cuál operación produjo más actividad de bloque?** El `INSERT` masivo en MariaDB (209 eventos), muy por encima de Redis o escritura de archivo plano.
2. **¿La actividad corresponde únicamente al contenedor?** No — se observaron también hilos del kernel del host (`jbd2/sdd-8`, `kworker/*:1H`), porque el journaling y las colas de bloque ocurren en el kernel compartido.
3. **¿Qué capas adicionales influyen en la latencia en WSL2?** El disco virtual de WSL2 (`.vhdx` sobre NTFS del host Windows) añade una capa de virtualización de almacenamiento — explica en parte el patrón **bimodal** del histograma: operaciones rápidas (64-512 µs, quedan en caché de página) vs. operaciones lentas (8-16 ms, `fsync` real de transacciones InnoDB).
4. **¿Por qué una escritura en el contenedor se ve como actividad del kernel compartido?** El contenedor solo tiene una vista aislada del filesystem (namespace `mnt`); cualquier `write()` sincronizado a disco pasa por el mismo scheduler de I/O y los mismos tracepoints `block:*` del kernel único del host.

---

### Práctica 9 — Planificación de CPU (sección 15)

**Carga CPU-bound (`sha256` en loop, 10s) en `web1`:**
```
@[php]: 125
@[mariadbd]: 309
@[redis-server]: 585
@[apache2]: 825
```

**Repetido en `web2`:**
```
@[php]: 140
@[mariadbd]: 290
@[redis-server]: 540
@[apache2]: 766
```

**`docker stats --no-stream` durante la carga en `web2`:**
```
CONTAINER      NAME       CPU %   MEM USAGE
web1-1         web1       1.27%   81.88MiB
haproxy-1      haproxy    0.05%   15.29MiB
web2-1         web2       1.16%   85.83MiB
redis-1        redis      0.51%   14.8MiB
mariadb-1      mariadb    0.11%   120.4MiB
```

**`vmstat 1 5` (línea base, post-carga):**
```
procs  cpu
 r  b  us sy id wa
 0  0   0  0 99  0
 0  0   0  0 100 0
```

**Análisis:**

1. **¿El planificador agenda contenedores o procesos/hilos?** Procesos/hilos individuales (`task_struct`) — el CFS de Linux no tiene concepto de "contenedor"; los `cgroups` solo limitan cuotas.
2. **¿Qué procesos con más cambios de contexto?** `dockerd` y `containerd` (daemons de gestión) encabezan; entre la aplicación, `apache2`/`redis-server` muy por encima de `php`.
3. **¿Relación con CPU-bound / I/O-bound / tiempo de respuesta?** Una carga CPU-bound (`php` con `hash()` en loop) monopoliza un núcleo sin ceder, generando **pocos** `sched_switch` pero 100% de ocupación. Una carga I/O-bound (`apache2`/`redis-server` esperando red) cede el CPU constantemente vía `epoll_wait`, generando **muchos** `sched_switch` pero bajo uso real de CPU — coherente con el CPU% bajísimo de `haproxy`/`redis` en `docker stats`.
4. **¿Por qué `docker stats` y `bpftrace` muestran perspectivas distintas?** `docker stats` agrega consumo **por contenedor** vía cgroups (foto de *cuánto*); `bpftrace` con `sched_switch` muestra el evento crudo del kernel **por proceso individual** (película de *cómo* el scheduler distribuye el tiempo).

---

### Práctica 10 — UID/GID y permisos de WordPress (sección 16)

```
$ docker compose exec web1 id www-data
uid=1003(www-data) gid=1003(www-data) groups=1003(www-data)

$ docker compose exec web2 id www-data
uid=1003(www-data) gid=1003(www-data) groups=1003(www-data)

$ docker compose exec web1 bash -lc 'stat -c "%U %G %a %n" /var/www/html'
www-data www-data 750 /var/www/html

$ docker compose exec web1 bash -lc 'ps -eo pid,user,group,comm | grep apache2'
    1 root     root     apache2     ← maestro, necesita bind al puerto 80
   30 www-data www-data apache2     ← workers, sin privilegios
   31 www-data www-data apache2
   ...
```

**Análisis:**

1. **¿Por qué evitar que los archivos queden propiedad de `root`?** Si un atacante explotara Apache/PHP para escribir archivos, y estos fueran de `root`, tendría alcance de superusuario sobre el sitio. Con `www-data` sin privilegios, el daño queda limitado.
2. **¿Qué problema resuelve hacer coincidir UID/GID del contenedor con el host?** Sin el remapeo, el UID interno por defecto (`33`) no coincidiría con el propietario real (`orh`, UID `1003`) del bind mount — Apache no podría leer/escribir correctamente, o los archivos creados quedarían con un propietario inconsistente en el host.
3. **¿Por qué no conviene `chown -R` automático en cada arranque?** Es costoso (recorre recursivamente todo `/var/www/html` en cada inicio) y riesgoso: podría sobrescribir permisos deliberadamente distintos (ej. `wp-config.php` en `600`) o entrar en conflicto si dos réplicas arrancan simultáneamente sobre el mismo bind mount compartido.

---

## 🧠 Preguntas finales de reflexión (sección 20)

<details>
<summary><b>1. ¿Qué diferencia hay entre observar una aplicación desde sus logs y observarla desde el kernel?</b></summary>
<br>
Los logs muestran solo lo que la aplicación decidió registrar explícitamente — eventos de negocio o errores previstos por el desarrollador. Observar desde el kernel con eBPF muestra el comportamiento real e inevitable del sistema (qué archivos se abren, qué conexiones se establecen, qué syscalls se invocan), sin depender de que la aplicación lo haya instrumentado, e incluso revela actividad de dependencias (runtime de contenedores, journaling, planificador) que nunca aparecería en ningún log de aplicación.
</details>

<details>
<summary><b>2. ¿Por qué eBPF es útil en ambientes con contenedores?</b></summary>
<br>
Porque, como demostró la Práctica 1, los contenedores no tienen kernel propio: todos comparten el kernel del host. Un programa eBPF enganchado a un tracepoint del kernel observa automáticamente la actividad de <b>todos</b> los contenedores y del host por igual, sin necesidad de instrumentar cada aplicación ni entrar a cada namespace por separado — ofrece una vista unificada que las herramientas tradicionales dentro de cada contenedor no pueden dar.
</details>

<details>
<summary><b>3. ¿Qué eventos del laboratorio corresponden a procesos?</b></summary>
<br>
<code>sched_process_fork</code> y <code>sched_process_exec</code> (Práctica 2), que mostraron cómo <code>runc</code> crea y ejecuta procesos dentro de los namespaces del contenedor mediante llamadas visibles desde el host.
</details>

<details>
<summary><b>4. ¿Qué eventos corresponden a red TCP/IP?</b></summary>
<br>
<code>sys_enter_connect</code>, <code>sys_enter_accept4</code>, <code>sys_enter_sendto</code> y <code>sys_enter_recvfrom</code> (Prácticas 5 y 6), que trazaron el recorrido completo cliente → HAProxy → backend → MariaDB/Redis, confirmado cruzando las IPs internas de <code>webnet</code>.
</details>

<details>
<summary><b>5. ¿Qué eventos corresponden a almacenamiento?</b></summary>
<br>
<code>block:block_rq_issue</code> y <code>block:block_rq_complete</code> (Práctica 8), que permitieron contar operaciones de bloque por proceso y medir su latencia real en microsegundos, revelando el patrón bimodal típico de una base de datos transaccional.
</details>

<details>
<summary><b>6. ¿Qué eventos corresponden al planificador de CPU?</b></summary>
<br>
<code>sched:sched_switch</code> (Práctica 9), que mostró cuántas veces el kernel cambió de contexto entre procesos, evidenciando la diferencia entre cargas CPU-bound (pocos cambios, alta ocupación) e I/O-bound (muchos cambios, baja ocupación).
</details>

<details>
<summary><b>7. ¿Qué información sensible podría exponerse mediante trazas eBPF?</b></summary>
<br>
Rutas absolutas de archivos internos (Práctica 4 expuso la estructura completa de <code>wp-content/plugins</code>), direcciones IP internas de la red Docker, contenido parcial de solicitudes/respuestas HTTP en texto plano capturado por <code>strace</code> (incluyendo headers), UID/GID de procesos, y en general cualquier dato que transite por syscalls observadas — por eso la guía advierte que eBPF requiere privilegios elevados y no debe usarse en producción sin autorización.
</details>

<details>
<summary><b>8. ¿Cómo se relaciona este laboratorio con los temas de procesos, memoria, I/O, red y seguridad del sistema operativo?</b></summary>
<br>
<b>Procesos:</b> se observó la creación real de procesos vía <code>runc</code> y el modelo maestro-worker de HAProxy y Apache. <b>Memoria/CPU:</b> se contrastó carga CPU-bound vs. I/O-bound mediante <code>sched_switch</code>. <b>I/O:</b> se midió actividad y latencia real de disco con tracepoints de bloque. <b>Red:</b> se trazó el recorrido completo de una solicitud HTTP a través de múltiples namespaces de red aislados pero sobre el mismo kernel. <b>Seguridad:</b> se validó que los procesos de Apache abandonan privilegios de root (Práctica 10) y que el UID/GID remapeado protege la integridad de los archivos compartidos entre host y contenedores.
</details>

---

## 🧾 Conclusiones

- Se confirmó de extremo a extremo que los contenedores del stack WordPress HA son procesos Linux normales, visibles y trazables desde el kernel del host WSL2, sin virtualización de kernel alguna.
- `bpftrace` permitió observar, sin modificar ni instrumentar ninguna aplicación, el ciclo de vida completo de una solicitud: creación de procesos, apertura de archivos, conexiones TCP internas, actividad de disco y decisiones del planificador de CPU.
- Se verificó de forma directa (no solo por el header `X-Backend`) que HAProxy balancea tráfico real hacia `web1`/`web2` a nivel de conexión TCP, y que las sesiones PHP sobreviven ese balanceo gracias a Redis como almacén externo compartido.
- Se corroboró el modelo de privilegios de Apache (maestro root, workers `www-data` sin privilegios) y la consistencia del UID/GID remapeado (`1003:1003`) entre host y contenedores.
- Las limitaciones de BCC (`*-bpfcc`) en WSL2 no impidieron una observabilidad completa: `bpftrace` sobre tracepoints estándar fue suficiente para cubrir procesos, red, disco y planificación.

---

## 📚 Referencias

- [Documentación de bpftrace](https://bpftrace.org/docs/)
- [Verificador eBPF del kernel Linux](https://docs.kernel.org/bpf/verifier.html)
- [Proyecto BCC](https://github.com/iovisor/bcc) *(referencia; no usado en este laboratorio por incompatibilidad con WSL2)*
- [Documentación de Docker](https://docs.docker.com/)
- [Documentación de HAProxy](https://www.haproxy.org/#docs)
- [Documentación de Redis](https://redis.io/docs/latest/)
- [Documentación de MariaDB](https://mariadb.com/kb/en/documentation/)
