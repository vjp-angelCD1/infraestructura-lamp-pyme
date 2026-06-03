# 04-2 - Instalación y Configuración de la Base de Datos (MariaDB)

Este documento detalla el despliegue y la configuración del gestor de bases de datos MariaDB, componente fundamental para la persistencia de datos de la infraestructura de la PYME.

## 1. Instalación del motor de base de datos

Ejecutar los siguientes comandos en la terminal para instalar el servidor de bases de datos desde los repositorios oficiales de Ubuntu:

```bash
sudo apt update
sudo apt install mariadb-server -y
```

## 2. Configuración inicial de seguridad

Ejecutar el asistente de configuración segura de MariaDB:

```bash
sudo mysql_secure_installation
```

## 3. Creación de la base de datos y del usuario

Acceder a la consola de MariaDB como usuario root:

```bash
sudo mysql -u root -p
```

Una vez dentro de la consola SQL, ejecutar los siguientes comandos:

```sql
-- Crear la base de datos para la aplicación
CREATE DATABASE web_db;

-- Crear un usuario específico para la aplicación
CREATE USER 'admin_pyme'@'localhost' IDENTIFIED BY 'PasswordSegura123';

-- Asignar privilegios completos al usuario sobre la base de datos
GRANT ALL PRIVILEGES ON web_db.* TO 'admin_pyme'@'localhost';

-- Aplicar los cambios realizados
FLUSH PRIVILEGES;

-- Salir de la consola SQL
EXIT;
```

## 4. Verificación y habilitación del servicio

Comprobar que el servicio se encuentra en ejecución:

```bash
sudo systemctl status mariadb
```

Habilitar el inicio automático del servicio al arrancar el sistema:

```bash
sudo systemctl enable mariadb
```