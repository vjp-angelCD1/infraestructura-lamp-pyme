# 05 - Guía de Operación y Mantenimiento

Este documento establece los protocolos de mantenimiento preventivo y correctivo para asegurar la estabilidad, seguridad y disponibilidad del stack LAMP en producción.

## 1. Mantenimiento Preventivo (Rutinas)

Para garantizar la salud del sistema, se establecen las siguientes tareas recurrentes:

| Frecuencia | Tarea | Comando / Acción |
| :--- | :--- | :--- |
| **Diario** | Revisión de logs | `sudo tail -n 50 /var/log/apache2/error.log` |
| **Semanal** | Actualización de paquetes | `sudo apt update && sudo apt upgrade -y` |
| **Mensual** | Auditoría de espacio | `df -h` |
| **Mensual** | Integridad de Backups | Verificar archivos en `/backup/` |

## 2. Gestión de Recursos y Servicios
El administrador debe supervisar el rendimiento del servidor para prevenir cuellos de botella:

* **Supervisión en tiempo real:** Utilizar el panel de **Netdata** en el puerto `19999` para métricas de CPU y memoria.
* **Gestión de procesos:** Si el servidor experimenta lentitud, identificar procesos pesados con:
    ```bash
    htop
    ```
* **Gestión de servicios:** Comprobar el estado operativo:
    ```bash
    sudo systemctl status apache2 mariadb
    ```

## 3. Protocolo de Gestión de Usuarios
Para mantener el principio de menor privilegio, se deben gestionar los accesos de la siguiente manera:

* **Crear nuevo usuario:** `sudo adduser nombre_usuario`
* **Permisos web:** Mantener siempre la propiedad correcta para evitar brechas:
    ```bash
    sudo chown -R www-data:www-data /var/www/html
    ```

## 4. Gestión de Incidencias
Ante cualquier error, se debe seguir este flujo de trabajo:
1.  **Diagnóstico:** Revisar `/var/log/apache2/error.log` y el estado del firewall (`sudo ufw status`).
2.  **Aislamiento:** Si el servicio está comprometido, detener el servicio web (`sudo systemctl stop apache2`).
3.  **Resolución:** Aplicar parches o restaurar desde backup si es necesario.
4.  **Registro:** Toda incidencia crítica debe quedar documentada en el `CHANGELOG.md` del repositorio.

---
> **Nota de gestión:** Ningún cambio de configuración en los archivos `/etc/apache2/` o `/etc/mysql/` debe realizarse sin haber sido previamente probado en un entorno de desarrollo y documentado en este manual.