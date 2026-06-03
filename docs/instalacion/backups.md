# 04-5 - Estrategia de Copias de Seguridad (Backups)

Este documento define la política de protección de datos de la PYME, asegurando la integridad y disponibilidad de la información mediante copias de seguridad automatizadas.

## 1. Política de Backup

- **Frecuencia:** Diaria.
- **Hora de ejecución:** 03:00 AM (fuera del horario laboral).
- **Retención:** Rotación de 30 días (se eliminan automáticamente los backups anteriores a un mes).
- **Destino:** Carpeta local `/backup/` (se recomienda sincronizar este destino con un almacenamiento externo o en la nube).

## 2. Script de Backup (`/usr/local/bin/backup_pyme.sh`)

Este script realiza una copia de seguridad de la base de datos y sincroniza los archivos de la aplicación web.

```bash
#!/bin/bash

# Configuración
FECHA=$(date +%Y-%m-%d)
BACKUP_DIR="/backup"
DB_USER="admin_pyme"
DB_PASS="PasswordSegura123"
DB_NAME="web_db"

# Crear directorios si no existen
mkdir -p $BACKUP_DIR/db
mkdir -p $BACKUP_DIR/web

# 1. Backup de la base de datos
mysqldump -u $DB_USER -p$DB_PASS $DB_NAME > $BACKUP_DIR/db/web_db_$FECHA.sql

# 2. Backup de los archivos web
rsync -avz /var/www/html/ $BACKUP_DIR/web/web_files_$FECHA/

# 3. Rotación: eliminar backups antiguos (más de 30 días)
find $BACKUP_DIR/ -type f -mtime +30 -delete

echo "Backup finalizado con éxito el $FECHA"
```

## 3. Programación automática mediante Cron

Para ejecutar el script diariamente a las 03:00 AM, editar el cron del usuario root:

```bash
sudo crontab -e
```

Añadir la siguiente línea:

```cron
0 3 * * * /usr/local/bin/backup_pyme.sh >> /var/log/backup_pyme.log 2>&1
```

## 4. Verificación de los Backups

Comprobar periódicamente que los archivos de copia de seguridad se están generando correctamente:

```bash
ls -lh /backup/db/
ls -lh /backup/web/
```

También se recomienda revisar el fichero de registro:

```bash
cat /var/log/backup_pyme.log
```