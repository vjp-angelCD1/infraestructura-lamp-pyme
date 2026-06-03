# 04-4 - Monitorización del Sistema (Netdata)

Este documento detalla la instalación y configuración de Netdata, la herramienta seleccionada para la monitorización en tiempo real de los recursos del servidor.

## 1. Instalación del agente

Netdata se instalará mediante el script oficial, que detecta automáticamente el sistema operativo y configura las dependencias necesarias.

Ejecutar el siguiente comando:

```bash
bash <(curl -Ss https://my-netdata.io/kickstart.sh)
```

## 2. Configuración del cortafuegos

Permitir el acceso al panel web de Netdata a través del puerto 19999:

```bash
sudo ufw allow 19999/tcp
```

## 3. Verificación del servicio

Comprobar que el servicio se encuentra en ejecución:

```bash
sudo systemctl status netdata
```

## 4. Acceso al panel de monitorización

Una vez instalado y en ejecución, el panel de monitorización podrá consultarse desde un navegador web mediante la siguiente dirección:

```text
http://IP_DEL_SERVIDOR:19999
```

Desde esta interfaz será posible supervisar en tiempo real el uso de CPU, memoria RAM, almacenamiento, red y otros recursos del sistema.