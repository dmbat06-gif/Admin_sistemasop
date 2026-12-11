# Política de copias de seguridad 3-2-1 — Alba Aérea

Memoria técnica de la política de copias de seguridad de la plataforma de gestión de flotas de drones **Alba Aérea** (Proyecto Drones): diseño, implementación con **restic**, automatización con **systemd timers** y prueba de recuperación ante desastres.

| | |
|---|---|
| **Herramienta** | restic ≥ 0.14 (cifrado AES-256 + Poly1305, deduplicación por bloques de tamaño variable, compresión zstd) |
| **Nodo de producción** | Proxmox VE 9.2 `tmqdmb` (centro) — contenedores LXC 101-107 |
| **Copia fuera de sitio** | Proxmox VE 9.3 `pve-home` (casa) — rest-server en modo *append-only* a través del túnel NetBird |
| **Planificación** | `proyecto-backup.timer` diario a las 02:00 con `Persistent=true` |
| **Retención** | 7 diarias · 4 semanales · 6 mensuales |

---

## 1. Mapa de servicios del proyecto

```
Internet ── Cloudflare Tunnel (CT107) ── Nginx (CT106) ── FastAPI (CT102) ── PostgreSQL+PostGIS (CT103)
                                              │                 │
                                     landing albaerea.es    Firebase Firestore (telemetría en tiempo real)
Red interna vmbr1 10.10.11.0/24: fw-prod nftables (CT101) · Prometheus/Grafana (CT104) · BIND9 (CT105)
```

| CT | Nombre | IP (vmbr1) | Servicios en marcha |
|---|---|---|---|
| 101 | fw-prod | 10.10.11.10 (y DHCP en vmbr0) | nftables, dnsmasq, NetBird |
| 102 | fastapi-backend | 10.10.11.20 | 7 APIs uvicorn en los puertos 8000-8006: `backend`, `acceso-api`, `cliente-api`, `contacto-api`, `correo-api`, `gestion-api`, `telemetria-api` |
| 103 | postgre-db | 10.10.11.30 | PostgreSQL 15 + PostGIS, base `drones` (28 MB, 49 tablas) |
| 104 | monitoring | 10.10.11.40 | Prometheus, Alertmanager, Grafana y Loki (logs centralizados que envía promtail desde cada CT) |
| 105 | dns | 10.10.11.50 | BIND9, zona `albaerea.es` |
| 106 | nginx | 10.10.11.60 | Nginx: landing, portal de gestión y panel, con certificados de Let's Encrypt |
| 107 | cloudflared | 10.10.11.70 | Túnel de Cloudflare |
| host | tmqdmb | 10.10.11.2 · 192.168.135.50 · NetBird 100.115.98.161 | Proxmox VE 9.2, un único SSD de 256 GB (LVM), sin LUKS |

### 1.1 Estado de partida (leído en los dos nodos el 11/12/2026)

Antes de esta práctica ya había copias de **imagen** con `vzdump`, pero ninguna copia **granular** ni cifrada en el cliente:

| Tarea existente | Nodo | Qué copia | Destino | Retención |
|---|---|---|---|---|
| `copia-nocturna` (03:00) | tmqdmb | CT101-106 (el 107 no está incluido) | `local` (`/var/lib/vz`, el mismo SSD) | solo la última |
| Copia al PBS de casa (03:30) | tmqdmb | todos los CT | PBS `casa` en `pve-home` por NetBird | 7 diarias, 4 semanales, 3 mensuales |
| Copia de casa (04:00) | pve-home | sus propios CT y VM | PBS `casa` (local) | la misma |
| Verificación PBS | pve-home | datastore `casa` | — | domingos 06:00 |

Carencias que cubre esta práctica:

- **Granularidad:** con `vzdump` hay que restaurar un contenedor entero para recuperar un fichero o una tabla. restic permite restaurar una ruta o la base de datos sola.
- **Volcado consistente de PostgreSQL:** la imagen de CT103 copia los ficheros de la base en caliente. `pg_dump` da un volcado lógico coherente que se puede cargar en cualquier PostgreSQL.
- **Inmutabilidad:** el usuario `centro@pbs` puede borrar copias del PBS. El rest-server en modo *append-only* no lo permite.
- **Cifrado en el cliente:** restic cifra siempre antes de que nada salga del centro; el PBS solo cifra si el almacenamiento `pbs-casa` tiene una clave de cifrado configurada (se comprueba en *Datacenter → Storage → pbs-casa → Encryption*).

**Hardware:** `tmqdmb` tiene un solo disco (SSD de 256 GB) y 16 GB libres en el grupo de volúmenes `pve`. `pve-home` tiene un NVMe de 512 GB, con el PBS en un volumen de 180 GB (36 GB usados). Ninguno de los dos nodos usa LUKS.

## 2. Inventario de datos, frecuencias y destinos

| Dato | Origen | Método | Ritmo de cambio | Frecuencia | Criticidad | Destinos |
|---|---|---|---|---|---|---|
| Base de datos `drones` (clientes, misiones, waypoints, telemetría, auditoría) | CT103 | `pg_dump` en SQL plano | Continuo | **Diaria** | Crítica | Local + remoto |
| Roles y permisos de PostgreSQL (`app_backend`, `grafana_ro`) | CT103 | `pg_dumpall --globals-only` | Bajo | **Diaria** | Alta | Local + remoto |
| Código de las 7 APIs (sin los `venv`) | CT102 `/app` (409 MB, ≈7 MB sin `venv`) | Copia de ficheros | Alto (desarrollo activo) | **Diaria** | Crítica | Local + remoto |
| Secretos de las APIs (Firebase, Brevo, BD) | CT102 `/etc/<servicio>/entorno` | Copia de ficheros | Bajo | **Diaria** | Crítica (secretos) | Local + remoto |
| Reglas del firewall, DHCP/DNS interno y NetBird | CT101 `/etc/nftables.conf`, `/etc/dnsmasq*`, `/etc/netbird` | Copia de ficheros | Medio | **Diaria** | Alta | Local + remoto |
| Sitios web (landing, gestión, panel) y proxy inverso | CT106 `/var/www/{alba-aerea,gestion,panel}`, `/etc/nginx` | Copia de ficheros | Medio | **Diaria** | Alta | Local + remoto |
| Certificados TLS | CT106 `/etc/letsencrypt` | Copia de ficheros | Cada 60-90 días | **Diaria** | Crítica (claves privadas) | Local + remoto |
| Logs centralizados (Loki) | CT104 `/etc/loki`, `/var/lib/loki` (44 MB) | Copia de ficheros | Continuo | **Diaria** | Media | Local + remoto |
| Zonas DNS de `albaerea.es` | CT105 `/etc/bind`, `/var/lib/bind` | Copia de ficheros | Bajo | **Diaria** | Alta | Local + remoto |
| Paneles y usuarios de Grafana, config. de Prometheus y Alertmanager | CT104 `/var/lib/grafana/grafana.db`, `/etc/prometheus`, `/etc/grafana` | Copia de ficheros | Medio | **Diaria** | Media | Local + remoto |
| Credencial y configuración del túnel de Cloudflare | CT107 `/etc/cloudflared` | Copia de ficheros | Muy bajo | **Diaria** | Crítica (secreto) | Local + remoto |
| Configuración de Proxmox y red del host | host `/etc/pve`, `/etc/network` | Copia de ficheros | Bajo | **Diaria** | Alta | Local + remoto |
| `/etc` completo de cada contenedor | CT101-107 | Copia de ficheros | Bajo | **Semanal** (domingo) | Media | Local + remoto |
| Lectura completa de los datos guardados | Repos local y remoto | `restic check --read-data-subset` | — | **Mensual** (1/12 cada mes) | — | — |

**Por qué todo lo crítico es diario aunque cambie poco:** restic deduplica, así que un fichero que no ha cambiado no ocupa nada en el snapshot nuevo (en la prueba, la segunda copia añadió 431 KiB frente a los 3,5 MiB de la primera). Copiar a diario lo que cambia poco no cuesta espacio y reduce el RPO a 24 h para todo.

**Qué NO se copia y por qué:**

- Entornos virtuales y cachés (`.venv`, `__pycache__`, `node_modules`): se regeneran con `pip`/`npm` (`config/exclusiones.txt`).
- Base de datos de series temporales de Prometheus (`/var/lib/prometheus`, 768 MB): es regenerable y voluminosa; el histórico importante está en PostgreSQL.
- `/var/lib/grafana` entero (1,2 GB, sobre todo plugins): solo se copia `grafana.db`; los plugins se reinstalan.
- La base `dron_management` de CT103: está vacía (0 tablas) y es un resto de una versión anterior. Si se vuelve a usar, se añade otra línea `PG_DB`.
- Ficheros de trabajo en `/root` de CT102: no forman parte del servicio.
- Firestore: es un servicio gestionado por Google con su propia redundancia. La telemetría que hay que conservar se guarda en `telemetria_historica` (PostgreSQL).
- Discos completos de los CT: los cubre la tarea ya existente de **Proxmox Backup Server** en `pve-home` (copias de imagen con `vzdump`, apartado 1.1). restic se encarga de la copia **granular** (un fichero, una tabla); PBS se encarga de levantar un contenedor entero. Son capas complementarias.

**Objetivos:** RPO ≤ 24 h · RTO ≤ 1 h para un servicio (restaurar un directorio o una base de datos).

## 3. Estrategia 3-2-1

```mermaid
flowchart LR
    subgraph CENTRO["Centro · nodo tmqdmb (Proxmox VE)"]
        direction TB
        P["<b>COPIA 1 · Producción</b><br/>CT101-107 + host<br/>PostgreSQL, web, DNS, firewall..."]
        S["Staging<br/>/var/backups/alba-aerea/staging<br/>pg_dump + rutas críticas<br/>+ MANIFIESTO.sha256"]
        L[("<b>COPIA 2 · Repo restic LOCAL</b><br/>/mnt/backup/restic-alba<br/>Soporte 1: LV pve/backup (SSD del centro)<br/>AES-256 · dedup · zstd")]
        P -->|"pct exec: pg_dump / tar<br/>02:00 · proyecto-backup.timer"| S
        S -->|"restic backup<br/>forget --prune 7/4/6<br/>check"| L
    end
    subgraph CASA["Casa · pve-home (fuera de sitio)"]
        direction TB
        R[("<b>COPIA 3 · Repo restic REMOTO</b><br/>rest-server --append-only<br/>Soporte 2: NVMe de pve-home, por red<br/>cifrado + inmutable para el centro")]
        PR["proyecto-prune-remoto.timer<br/>domingo 12:00<br/>clave admin solo en casa"]
        PBS["Proxmox Backup Server<br/>(imágenes completas de los CT)"]
        PR -.->|"forget --prune local"| R
    end
    L ==>|"restic copy<br/>túnel NetBird (WireGuard)"| R
    P -.->|"vzdump (complementario)"| PBS
    T["/tmp/restore_test<br/>prueba de restauración<br/>sha256 + recuento de filas"]
    L -->|"restic restore"| T
    R -->|"restic restore --remoto"| T
```

| Regla | Cómo se cumple |
|---|---|
| **3 copias** | (1) Datos en producción en los CT del nodo `tmqdmb` · (2) repositorio restic local · (3) repositorio restic remoto en `pve-home` |
| **2 soportes distintos** | (1) Volumen LVM dedicado `pve/backup` en el SSD SATA de `tmqdmb`, montado en `/mnt/backup` · (2) NVMe de otra máquina, `pve-home`, accedido por red (HTTP vía rest-server). `tmqdmb` solo tiene un disco, así que la copia local protege frente a errores lógicos (borrados, ransomware dentro de un CT, actualizaciones fallidas), pero no frente a la avería del SSD. Esa avería la cubre la copia de `pve-home`. Mejora prevista: un segundo disco o un USB en el centro |
| **1 fuera de sitio** | `pve-home` está en otro edificio (casa), con otra conexión y otra alimentación eléctrica |
| **…cifrada e inmutable** | Los datos salen del centro ya cifrados (restic cifra en el cliente; `pve-home` nunca ve nada en claro). El rest-server está en modo `--append-only`: desde el centro solo se pueden **añadir** snapshots, no borrarlos ni sobrescribirlos. Un ransomware o un `rm -rf` con root en `tmqdmb` no puede destruir la copia 3 |

El purgado del repositorio remoto no lo hace el centro (no tiene permiso), sino un temporizador en `pve-home` con una **clave de repositorio distinta** que nunca sale de casa.

## 4. Herramienta: por qué restic

| Requisito | restic |
|---|---|
| Cifrado fuerte | AES-256 en modo CTR + autenticación Poly1305-AES. La clave maestra va cifrada con la contraseña (derivada con scrypt) |
| Deduplicación granular | Trocea los ficheros en bloques de tamaño variable (*content-defined chunking*, Rabin): un cambio en medio de un fichero solo genera bloques nuevos alrededor del cambio |
| Copias incrementales | Todas las copias son "completas" a efectos de restauración, pero solo se suben los bloques nuevos |
| Réplica entre repositorios | `restic copy` copia snapshots de un repo a otro sin volver a leer los datos de origen; con `--copy-chunker-params` la deduplicación se mantiene entre ambos |
| Inmutabilidad | rest-server oficial con `--append-only` |
| Verificación | `restic check` (estructura) y `--read-data-subset` (descifra y comprueba datos reales) |

Frente a BorgBackup, restic permite usar el mismo binario contra disco local y contra un servidor HTTP, y `restic copy` resuelve la réplica 3-2-1 de forma nativa. Borg necesitaría acceso SSH al servidor remoto y otra herramienta (rclone) para replicar.

**Decisión de diseño — volcado en SQL plano:** `pg_dump --format=plain` sin comprimir. Un volcado `-Fc` (comprimido) cambia entero de un día a otro y anula la deduplicación; en texto plano, restic solo guarda los bloques que cambian y luego los comprime con zstd.

## 5. Implementación paso a paso

### 5.1 Estructura del repositorio

```
alba-aerea-backup/
├── README.md                         ← esta memoria
├── scripts/
│   ├── alba-backup.sh                ← script principal: volcado, backup, prune, check, copy
│   ├── alba-restore-test.sh          ← prueba de restauración en /tmp/restore_test
│   ├── alba-check.sh                 ← verificación mensual profunda
│   └── luks-header-backup.sh         ← (opcional) copia de cabecera LUKS2
├── config/
│   ├── alba-backup.env.example       ← rutas de repositorios y ficheros de contraseña
│   ├── objetivos.conf                ← inventario de rutas por contenedor
│   └── exclusiones.txt
├── systemd/                          ← nodo tmqdmb
│   ├── proyecto-backup.service / .timer
│   └── proyecto-check.service / .timer
├── pve-home/                         ← servidor fuera de sitio
│   ├── rest-server.service           ← escucha solo en la IP de NetBird
│   ├── alba-prune-remoto.sh
│   └── proyecto-prune-remoto.service / .timer
└── docs/
    ├── GUIA-EVIDENCIAS.md            ← comandos para generar las capturas
    └── evidencias/                   ← capturas de pantalla
```

### 5.2 Nodo `tmqdmb`: instalación y secretos

```bash
apt install restic
restic version            # ≥ 0.14 (compresión y restic copy --from-repo)

# Volumen dedicado para el repositorio local. tmqdmb tiene un solo SSD y
# 16 GB libres en el VG "pve": se crea un LV normal (no thin) de 10 GB,
# separado de los discos de los CT, para que un repo lleno no afecte a nada más.
vgs pve                                   # comprobar VFree
lvcreate -L 10G -n backup pve
mkfs.ext4 -L backup /dev/pve/backup
mkdir -p /mnt/backup
echo 'LABEL=backup /mnt/backup ext4 defaults,noatime,nofail 0 2' >> /etc/fstab
systemctl daemon-reload && mount /mnt/backup
df -h /mnt/backup

# Configuración y contraseñas: solo legibles por root
install -d -m 700 /etc/alba-backup
cp config/objetivos.conf config/exclusiones.txt /etc/alba-backup/
cp config/alba-backup.env.example /etc/alba-backup/alba-backup.env
openssl rand -base64 48 > /etc/alba-backup/restic-local.pass
openssl rand -base64 48 > /etc/alba-backup/restic-remoto.pass
chmod 600 /etc/alba-backup/*
chown -R root:root /etc/alba-backup
ls -l /etc/alba-backup        # -rw------- root root

install -m 750 scripts/alba-*.sh /usr/local/sbin/
```

Ningún script contiene contraseñas: leen las rutas de `alba-backup.env` y restic lee la clave desde `RESTIC_PASSWORD_FILE`. La URL del repositorio remoto, que incluye la credencial del rest-server, está en `repo-remoto.url` (también `600`) y se pasa con `RESTIC_REPOSITORY_FILE`, así no aparece en `ps` ni en los logs.

> ⚠️ **Custodia de las contraseñas:** sin ellas, las copias son irrecuperables. Hay que guardar una copia de `restic-local.pass` y `restic-remoto.pass` en un gestor de contraseñas y otra impresa en sobre cerrado, fuera del servidor.

### 5.3 Inicialización del repositorio local

```bash
set -a; source /etc/alba-backup/alba-backup.env; set +a
restic init --repository-version 2       # formato 2 = con compresión
restic cat config                        # comprobación
```

### 5.4 `pve-home`: repositorio remoto inmutable

Se instala en el **host `pve-home`**, igual que el PBS que ya hay allí, porque es el que tiene NetBird (100.115.135.118). Los datos van en un volumen propio del thin pool `pve/data` (348 GB, con mucho espacio libre):

```bash
# Volumen de 40 GB para los repositorios restic
lvcreate -V 40G -T pve/data -n restic-store
mkfs.ext4 -L restic-store /dev/pve/restic-store
mkdir -p /srv/restic
echo 'LABEL=restic-store /srv/restic ext4 defaults,noatime,nofail 0 2' >> /etc/fstab
systemctl daemon-reload && mount /srv/restic

# restic (para el purgado) y rest-server oficial
apt install restic
#   rest-server: binario de github.com/restic/rest-server/releases
useradd --system --home /srv/restic --shell /usr/sbin/nologin rest-server
chown rest-server:rest-server /srv/restic && chmod 700 /srv/restic
install -m 755 rest-server /usr/local/bin/

# Usuario HTTP "tmqdmb" (con --private-repos solo puede usar /srv/restic/tmqdmb)
apt install apache2-utils
install -d -m 750 -g rest-server /etc/rest-server
htpasswd -B -c /etc/rest-server/.htpasswd tmqdmb
chgrp rest-server /etc/rest-server/.htpasswd && chmod 640 /etc/rest-server/.htpasswd

cp pve-home/rest-server.service /etc/systemd/system/
systemctl daemon-reload && systemctl enable --now rest-server
```

El servicio escucha **solo en la IP de NetBird** (`--listen 100.115.135.118:8000`), así que no es accesible desde la LAN de casa ni desde Internet, y exige usuario y contraseña (`.htpasswd` con bcrypt). Como capa opcional se puede limitar además el puerto a la IP de `tmqdmb` (en el despliegue no se aplicó, para no interferir con las tablas que gestiona el gestor de firewall):

```bash
nft add table inet restic
nft add chain inet restic input '{ type filter hook input priority 0; policy accept; }'
nft add rule inet restic input ip saddr 100.115.98.161 tcp dport 8000 accept
nft add rule inet restic input tcp dport 8000 drop
```

El tráfico va dentro del túnel WireGuard de NetBird y, además, los datos ya viajan cifrados por restic. Si se quiere TLS también en el rest-server, se añaden `--tls --tls-cert --tls-key`.

En `tmqdmb`, la URL del repositorio remoto:

```bash
echo 'rest:http://tmqdmb:CONTRASEÑA_HTPASSWD@100.115.135.118:8000/tmqdmb/' \
  > /etc/alba-backup/repo-remoto.url
chmod 600 /etc/alba-backup/repo-remoto.url
```

Inicialización con los **mismos parámetros de troceado** que el repo local (imprescindible para que `restic copy` no duplique datos):

```bash
# env -u: si RESTIC_REPOSITORY está cargada, restic no acepta además --repository-file
env -u RESTIC_REPOSITORY -u RESTIC_PASSWORD_FILE \
restic init --repository-file /etc/alba-backup/repo-remoto.url \
            --password-file  /etc/alba-backup/restic-remoto.pass \
            --from-repo "$RESTIC_REPOSITORY" \
            --from-password-file /etc/alba-backup/restic-local.pass \
            --copy-chunker-params
```

Clave de administración solo para `pve-home` (la usa el purgado; el centro no la conoce):

```bash
# En el host pve-home
install -d -m 700 /etc/alba-backup
openssl rand -base64 48 > /etc/alba-backup/restic-remoto-admin.pass
chmod 600 /etc/alba-backup/restic-remoto-admin.pass
restic -r /srv/restic/tmqdmb key add \
       --new-password-file /etc/alba-backup/restic-remoto-admin.pass
#   (pide una vez la contraseña de restic-remoto.pass)

install -m 750 pve-home/alba-prune-remoto.sh /usr/local/sbin/
cp pve-home/proyecto-prune-remoto.{service,timer} /etc/systemd/system/
systemctl daemon-reload && systemctl enable --now proyecto-prune-remoto.timer
```

### 5.5 Primera copia completa e incremental

```bash
/usr/local/sbin/alba-backup.sh
```

El script:

1. Comprueba que el disco de backup está montado y que el repositorio abre.
2. Vuelca `drones` y los roles desde el CT103 y guarda un **recuento exacto de filas por tabla**.
3. Copia las rutas de `objetivos.conf` desde cada CT con `pct exec … tar` (conserva permisos, propietarios, ACL y atributos extendidos).
4. Genera `MANIFIESTO.sha256` con el hash de cada fichero.
5. `restic backup` → `forget --prune` → `check` → `restic copy` al remoto.
6. Si algo falla, sigue con el resto, termina con código ≠ 0 (systemd marca el servicio como fallido) y, opcionalmente, avisa por Telegram.

**Comprobación de la deduplicación:** se hacen cambios simulados y se lanza una segunda copia.

```bash
pct exec 106 -- sh -c 'echo "<!-- cambio $(date) -->" >> /var/www/alba-aerea/index.html'
pct exec 103 -- runuser -u postgres -- psql -d drones -c \
  "INSERT INTO audit_logs (evento, detalles) VALUES ('PRUEBA_BACKUP','cambio simulado');"
/usr/local/sbin/alba-backup.sh
restic snapshots
restic diff <id_snapshot_1> <id_snapshot_2>
restic stats --mode raw-data
```

En la salida de la segunda copia hay que fijarse en dos líneas: `Files: X new, Y changed, Z unmodified` (casi todo `unmodified`) y `Added to the repository:` (solo unos KiB). Esa es la prueba de que la copia es incremental y deduplicada.

Resultado obtenido al probar los scripts en laboratorio:

| Copia | Ficheros | Añadido al repositorio | Guardado tras comprimir |
|---|---|---|---|
| 1ª (completa) | 55 nuevos | 5,18 MiB | 3,57 MiB |
| 2ª (tras cambios) | 1 nuevo, 6 cambiados, 49 sin cambios | 2,07 MiB | 0,42 MiB |

### 5.6 Automatización con systemd timers

```bash
cp systemd/proyecto-*.service systemd/proyecto-*.timer /etc/systemd/system/
systemd-analyze verify /etc/systemd/system/proyecto-backup.{service,timer}
systemctl daemon-reload
systemctl enable --now proyecto-backup.timer proyecto-check.timer
systemctl list-timers 'proyecto-*'
```

| Unidad | Programación | Qué hace |
|---|---|---|
| `proyecto-backup.timer` | `OnCalendar=*-*-* 02:00:00` | Copia diaria; los domingos añade el bloque semanal |
| `proyecto-check.timer` | `OnCalendar=*-*-01 04:00:00` | Día 1 de cada mes: `check --read-data-subset=M/12` en los dos repos |
| `proyecto-prune-remoto.timer` (pve-home) | `OnCalendar=Sun *-*-* 12:00:00` | Retención en el repo remoto |

Detalles de las unidades:

- **`Persistent=true`**: systemd guarda en `/var/lib/systemd/timers/` la hora de la última ejecución. Si el nodo estaba apagado a las 02:00, la copia pendiente se lanza al arrancar.
- `Type=oneshot` y `EnvironmentFile=` con el `.env` de permisos `600`.
- `RequiresMountsFor=/mnt/backup`: no arranca hasta que el disco de backup está montado.
- `Nice=10` y prioridad de E/S baja para no afectar al panel ni a la API.
- `RandomizedDelaySec=5min`, para no coincidir exactamente con otras tareas programadas.
- Rutas absolutas a todos los binarios (`/usr/bin/restic`, `/usr/sbin/pct`, `/bin/tar`), así el script funciona igual con el `PATH` reducido de systemd.
- La salida va al journal (`journalctl -u proyecto-backup`) y a `/var/log/alba-backup.log`.
- `flock` impide que se solapen dos copias (por ejemplo, una manual y la del timer).

Prueba manual sin esperar a las 02:00:

```bash
systemctl start proyecto-backup.service
systemctl status proyecto-backup.service
journalctl -u proyecto-backup -n 50 --no-pager
```

### 5.7 Política de retención y purgado

```bash
restic forget --host tmqdmb --group-by host \
       --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune
```

Se conservan como máximo **17 puntos de restauración**, que cubren unos 6 meses: los últimos 7 días, uno por semana del último mes y uno por mes del último semestre. `--prune` elimina del repositorio los bloques que ya no usa ningún snapshot. En el repo local lo hace el propio script cada noche. En el remoto lo hace `pve-home` cada domingo, porque el centro no tiene permiso para borrar.

## 6. Prueba de recuperación ante desastres

> Una copia de seguridad no comprobada no se considera válida.

`alba-restore-test.sh` automatiza la validación **sin tocar producción**:

| Opción | Efecto |
|---|---|
| *(sin opciones)* | Restaura el último snapshot completo del repo local en `/tmp/restore_test/` |
| `--ruta ct106/var/www` | Restaura solo esa ruta |
| `--bd` | Carga el volcado en una base **temporal** `drones_restore_test` y compara el recuento de filas tabla a tabla |
| `--remoto` | Restaura desde la copia fuera de sitio (`pve-home`) |

### a) Simulación del desastre

Se borra el directorio web de la landing en el CT106. Por precaución, en lugar de `rm` se mueve fuera del árbol web, así hay red de seguridad si la prueba fallara:

```bash
pct exec 106 -- mv /var/www/alba-aerea /root/alba-aerea.ANTES_DR
pct exec 106 -- ls -la /var/www/            # el sitio ya no existe
curl -sI http://10.10.11.60/ | head -1        # Nginx responde 404/403 (IP de CT106)
```

### b) Restauración en ubicación aislada y validación

```bash
/usr/local/sbin/alba-restore-test.sh --bd        # desde el repo local, con prueba de la BD
/usr/local/sbin/alba-restore-test.sh --remoto --ruta ct106/var/www   # desde pve-home
```

Comprobaciones que hace el script:

1. `restic restore latest --target /tmp/restore_test`
2. `sha256sum -c MANIFIESTO.sha256`: cada fichero restaurado coincide byte a byte con el que había en producción el día de la copia.
3. Con `--bd`: `createdb drones_restore_test` → carga del `.sql` con `ON_ERROR_STOP` → recuento de filas comparado con el que se guardó durante la copia → `dropdb`.
4. `restic check` del repositorio.

Salida esperada (obtenida en laboratorio):

```
==> Validando integridad con el manifiesto SHA-256
[OK] 55 ficheros verificados: todos coinciden con el original

==> Restaurando drones.sql en la base TEMPORAL 'drones_restore_test' (CT103)
[OK] Volcado cargado sin errores
    TABLA                            EN COPIA   RESTAURADO
    audit_logs                            800          800
    ...
    telemetria_historica                21000        21000
[OK] Recuento de filas idéntico en todas las tablas

==> restic check del repositorio LOCAL
no errors were found
✔ PRUEBA DE RESTAURACIÓN SUPERADA
```

### c) Verificación de integridad del repositorio

```bash
restic check                              # estructura: índices, árboles, snapshots
restic check --read-data-subset=10%       # además descifra y verifica el 10 % de los datos
```

### d) Vuelta a producción (solo después de validar)

```bash
R=/tmp/restore_test/var/backups/alba-aerea/staging
tar --numeric-owner -C "$R/ct106" -cf - var/www/alba-aerea \
  | pct exec 106 -- tar --numeric-owner -C / -xf -
pct exec 106 -- nginx -t && pct exec 106 -- systemctl reload nginx
curl -sI http://10.10.11.60/ | head -1      # 200 OK
curl -s -o /dev/null -w '%{http_code}' http://10.10.11.60/ | grep -q 200 \
  && pct exec 106 -- rm -rf /root/alba-aerea.ANTES_DR   # solo si la web vuelve a responder
```

Si el desastre fuera una tabla borrada (por ejemplo, `DROP TABLE waypoints`), se recupera solo esa tabla desde la base temporal:

```bash
pct exec 103 -- runuser -u postgres -- sh -c \
  'pg_dump -d drones_restore_test -t public.waypoints | psql -d drones'
```

## 7. (Opcional) Hardening: cabecera LUKS2

> **No aplica en este proyecto.** `lsblk -o NAME,FSTYPE | grep -c crypto_LUKS` devuelve 0 en `tmqdmb` y en `pve-home`: ningún volumen está cifrado con LUKS2. El procedimiento queda documentado y el script preparado para cuando se cifre el volumen de backup o un disco externo.

Si un volumen cifrado con LUKS2 pierde su cabecera, los datos son irrecuperables aunque se sepa la contraseña. `scripts/luks-header-backup.sh` hace:

```bash
cryptsetup luksHeaderBackup /dev/sdX2 --header-backup-file luks-header_<host>_<uuid>_<fecha>.img
sha256sum …img > …img.sha256      # chmod 400
```

La imagen se copia a un USB que se **desconecta y se guarda fuera de línea** (air-gapped), nunca en los repositorios en red. Después se borra del servidor con `shred -u`. Para recuperar: `cryptsetup luksHeaderRestore /dev/sdX2 --header-backup-file …img`.

## 7b. Despliegue realizado (11/12/2026)

| Paso | Resultado |
|---|---|
| restic 0.18.0 en los dos nodos, rest-server 0.15.0 en `pve-home` (SHA-256 verificado) | ✔ |
| LV `pve/backup` de 10 GB en `/mnt/backup` (tmqdmb) y LV thin `pve/restic-store` de 40 GB en `/srv/restic` (pve-home) | ✔ |
| Repositorio local `1efdb445` y remoto `88abc2b8` con los mismos parámetros de troceado | ✔ |
| 1ª copia: 7.496 ficheros, 37,5 MiB leídos, **28,4 MiB guardados** | ✔ |
| 2ª copia: 4 nuevos, 11 cambiados, 7.481 sin cambios, **1,4 MiB guardados** | ✔ |
| `alba-restore-test.sh --bd`: 7.490 ficheros verificados con SHA-256 y recuento de filas idéntico | ✔ |
| `alba-restore-test.sh --remoto --ruta ct106/var/www`: 73 ficheros verificados | ✔ |
| `restic forget` contra el remoto desde el centro: **403 Forbidden** (append-only) | ✔ |
| `proyecto-backup.timer` (02:00) y `proyecto-check.timer` (día 1, 04:00) activos | ✔ |
| Purgado del remoto en `pve-home` | Pendiente de la clave de administración (abajo) |

**Incidencia corregida durante el despliegue:** la primera prueba de restauración falló en un único fichero, `/etc/pve/.version`. Es un fichero virtual de pmxcfs que cambia de contenido sin cambiar de tamaño ni de fecha, así que restic lo consideraba igual. Se añadieron a `exclusiones.txt` los ficheros de estado de pmxcfs (`.version`, `.members`, `.vmlist`, `.clusterlog`, `.rrd`, `.debug`), que no son configuración, y la prueba pasó con 0 fallos.

**Pendiente (requiere al administrador, porque implica pasar una contraseña entre nodos):** crear la clave de administración del repo remoto y activar el purgado en `pve-home`:

```bash
# En tmqdmb: mostrar la contraseña del repo remoto (para teclearla una vez en pve-home)
cat /etc/alba-backup/restic-remoto.pass
# En pve-home:
openssl rand -base64 48 > /etc/alba-backup/restic-remoto-admin.pass
chmod 600 /etc/alba-backup/restic-remoto-admin.pass
restic -r /srv/restic/tmqdmb key add --new-password-file /etc/alba-backup/restic-remoto-admin.pass
chown -R rest-server:rest-server /srv/restic/tmqdmb
systemctl enable --now proyecto-prune-remoto.timer
```

## 8. Evidencias de verificación

Capturas tomadas en `tmqdmb` el 11/12/2026, guardadas en [`img/`](img/). Los comandos exactos de cada una están en [`docs/GUIA-EVIDENCIAS.md`](docs/GUIA-EVIDENCIAS.md).

| # | Evidencia | Captura |
|---|---|---|
| 1 | Permisos 600 de los secretos y sin contraseñas en el script | `permisos-proyectos.png` |
| 2 | Primera copia completa por systemd | `primeracopia.png` |
| 3 | **Próxima ejecución programada** (`Persistent=true`) | `listtimers.png` |
| 4 | Desastre simulado en CT106 | `desastresimulado.png` |
| 5 | **Restauración correcta en `/tmp/restore_test`** | `restauracion.png` |
| 6 | Integridad del repositorio local (`restic check`) | `restauracion2.png` |
| 7 | Restauración desde la copia fuera de sitio (pve-home) | `restauracionfuera.png` |
| 8 | Vuelta a producción y validación de nginx | `restauracionfuera2.png` |

### 1. Permisos de los secretos

`/etc/alba-backup` solo es legible por root (`-rw-------`) y el script no contiene contraseñas: solo referencia los ficheros `*.pass` mediante `RESTIC_PASSWORD_FILE`.

![Permisos de los secretos](img/permisos-proyectos.png)

### 2. Primera copia completa

Ejecución del servicio `proyecto-backup` lanzada por systemd y finalizada correctamente.

![Primera copia](img/primeracopia.png)

### 3. Próxima ejecución programada (`systemctl list-timers`)

La copia diaria se ejecuta a las 02:00 (con un retardo aleatorio) y la comprobación mensual el día 1. `Persistent=true` garantiza que una ejecución perdida con el nodo apagado se lanza al arrancar.

![systemctl list-timers](img/listtimers.png)

### 4. Desastre simulado

Se mueve `/var/www/alba-aerea` del CT106 fuera de su sitio (red de seguridad en lugar de `rm`) y se comprueba que la web deja de servirse.

![Desastre simulado](img/desastresimulado.png)

### 5. Restauración correcta en `/tmp/restore_test`

Restauración del último snapshot del repositorio local en una ruta aislada; los ficheros de la web aparecen con sus propietarios y permisos originales.

![Prueba de restauración](img/restauracion.png)

### 6. Integridad del repositorio local (`restic check`)

![restic check local](img/restauracion2.png)

### 7. Restauración desde la copia fuera de sitio (pve-home)

Restauración desde el repositorio remoto append-only, validación de los 73 ficheros con el manifiesto SHA-256 y `restic check` del remoto sin errores.

![Restauración remota](img/restauracionfuera.png)

### 8. Vuelta a producción

Copia de los ficheros validados al CT106, comprobación de la configuración de nginx y recarga del servicio.

![Vuelta a producción](img/restauracionfuera2.png)

---

*Proyecto Drones — Alba Aérea*
