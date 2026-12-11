# Guía para generar las evidencias de la práctica

Orden de comandos para obtener las capturas que pide la práctica. Todo se ejecuta como **root en el nodo `tmqdmb`**, salvo donde dice `pve-home`. Antes de empezar, el despliegue de los apartados 5.2 a 5.6 del [README](../README.md) tiene que estar hecho.

Guarda cada captura en `docs/evidencias/` con el nombre indicado. Las tres marcadas con ★ son las obligatorias del enunciado.

Al principio de cada sesión de terminal, carga la configuración para que `restic` sepa qué repositorio y qué contraseña usar:

```bash
set -a; source /etc/alba-backup/alba-backup.env; set +a
alias restic-remoto='env -u RESTIC_REPOSITORY RESTIC_REPOSITORY_FILE=$REMOTO_REPOSITORY_FILE RESTIC_PASSWORD_FILE=$REMOTO_PASSWORD_FILE restic'
```

---

## 0. Preparación

```bash
restic version                          # debe ser 0.14 o superior
mountpoint /mnt/backup                  # "/mnt/backup is a mountpoint"
restic cat config | head -5             # el repo local abre
restic-remoto cat config | head -5      # el repo remoto abre por Netbird
```

Si `restic snapshots` ya muestra copias de pruebas anteriores y quieres empezar limpio, crea el repositorio de nuevo **solo en el local** (en el remoto no se puede borrar desde el centro, y es lo correcto).

## 1. Permisos de los secretos `01-permisos-secretos.png`

```bash
ls -l /etc/alba-backup/
grep -n -i "pass\|password" /usr/local/sbin/alba-backup.sh | head
```

Qué tiene que verse: todos los ficheros con `-rw------- root root` y que el script solo menciona **rutas** a ficheros de contraseña, nunca la contraseña.

## 2. Primera copia completa → `02-primera-copia.png`

```bash
systemctl start proyecto-backup.service
journalctl -u proyecto-backup -n 60 --no-pager
```

Qué tiene que verse: `Files: N new, 0 changed, 0 unmodified`, la línea `Added to the repository: …` y `===== Fin correcto =====`.

## 3. Cambios simulados y copia incremental → `03-copia-incremental-dedup.png`

```bash
pct exec 106 -- sh -c 'echo "<!-- cambio $(date) -->" >> /var/www/alba-aerea/index.html'
pct exec 103 -- runuser -u postgres -- psql -d drones -c \
  "INSERT INTO audit_logs (evento, detalles) VALUES ('PRUEBA_BACKUP','cambio simulado');"

systemctl start proyecto-backup.service
journalctl -u proyecto-backup -n 60 --no-pager | grep -E "Files:|Dirs:|Added to the repository|Fin"

restic snapshots --compact
restic diff <ID_SNAPSHOT_1> <ID_SNAPSHOT_2>
restic stats --mode raw-data
```

> Antes, comprueba que existen `index.html` y las columnas de `audit_logs`: `pct exec 106 -- ls /var/www/alba-aerea` y `pct exec 103 -- runuser -u postgres -- psql -d drones -c '\d audit_logs'`. Si no coinciden, cambia el fichero o la tabla por otros reales.

Qué tiene que verse: casi todos los ficheros `unmodified`, unos pocos KiB añadidos frente a los MiB de la primera copia, y `restic diff` listando solo los ficheros tocados (`M` = modificado).

## 4. ★ Listado de snapshots → `04-restic-snapshots.png`

```bash
restic snapshots
restic-remoto snapshots
```

Qué tiene que verse: los mismos snapshots en el repo local y en el remoto de `pve-home` (mismo ID corto, porque `restic copy` los replica).

## 5. ★ Próxima ejecución programada → `05-list-timers.png`

```bash
systemctl list-timers 'proyecto-*' --all
systemctl cat proyecto-backup.timer | grep -E "OnCalendar|Persistent"
```

Qué tiene que verse: `proyecto-backup.timer` con la columna **NEXT** a las 02:00 (más el margen aleatorio de hasta 5 min), la columna **LAST** con la ejecución de antes, y `Persistent=true`.

Para demostrar `Persistent=true` (opcional, muy visual): apaga el nodo antes de las 02:00, enciéndelo después y ejecuta `journalctl -u proyecto-backup -b`: la copia se ha lanzado sola al arrancar.

## 6. Desastre simulado → `06-desastre-simulado.png`

```bash
pct exec 106 -- mv /var/www/alba-aerea /root/alba-aerea.ANTES_DR   # red de seguridad en vez de rm
pct exec 106 -- ls -la /var/www/
curl -sI http://10.10.11.60/ | head -1                           # 404 o 403
```

## 7. ★ Restauración en `/tmp/restore_test` → `07-restore-test-local-bd.png`

```bash
/usr/local/sbin/alba-restore-test.sh --bd
ls -la /tmp/restore_test/var/backups/alba-aerea/staging/ct106/var/www/alba-aerea/
```

Qué tiene que verse: `[OK] N ficheros verificados`, la tabla de recuento de filas con los mismos números en las dos columnas, `no errors were found` y `✔ PRUEBA DE RESTAURACIÓN SUPERADA`. Si la salida no cabe en una pantalla, haz dos capturas o guarda también el log:

```bash
/usr/local/sbin/alba-restore-test.sh --bd 2>&1 | tee docs/evidencias/07-restore-test.log
```

## 8. Restauración desde la copia fuera de sitio → `08-restore-test-remoto.png`

```bash
/usr/local/sbin/alba-restore-test.sh --remoto --ruta ct106/var/www
```

Después, devuelve la web a producción (apartado 6 d del README) y comprueba que vuelve a responder `200 OK`:

```bash
R=/tmp/restore_test/var/backups/alba-aerea/staging
tar --numeric-owner -C "$R/ct106" -cf - var/www/albaerea | pct exec 106 -- tar --numeric-owner -C / -xf -
pct exec 106 -- nginx -t && pct exec 106 -- systemctl reload nginx
curl -sI http://10.10.11.60/ | head -1
pct exec 106 -- rm -rf /root/alba-aerea.ANTES_DR
```

## 9. Integridad del repositorio

```bash
restic check
restic check --read-data-subset=10%
```

Qué tiene que verse: `no errors were found` en los dos.

