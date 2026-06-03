# 04-1 - Instalación y Configuración del Servidor Web (Apache)

Este documento detalla el despliegue y la configuración del servidor web Apache junto con el intérprete PHP, componentes esenciales para servir contenido web dinámico en la infraestructura de la PYME.

## 1. Instalación de los paquetes necesarios

Actualizar los repositorios del sistema e instalar Apache y PHP:

```bash
sudo apt update
sudo apt install apache2 php libapache2-mod-php -y
```

## 2. Configuración del servicio Apache

Habilitar el servicio para que se inicie automáticamente al arrancar el sistema:

```bash
sudo systemctl enable apache2
```

Iniciar el servicio inmediatamente:

```bash
sudo systemctl start apache2
```

## 3. Configuración de permisos del directorio web

Asignar la propiedad del directorio web al usuario utilizado por Apache:

```bash
sudo chown -R www-data:www-data /var/www/html
```

Establecer permisos de lectura y ejecución sobre los archivos del sitio web:

```bash
sudo chmod -R 755 /var/www/html
```

## 4. Verificación del servicio

Comprobar que Apache se encuentra en ejecución:

```bash
sudo systemctl status apache2
```

## 5. Verificación desde el navegador

Acceder desde un navegador web a la dirección IP del servidor:

```text
http://IP_DEL_SERVIDOR
```

Si la instalación se ha realizado correctamente, se mostrará la página predeterminada de Apache.