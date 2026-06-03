# 04-3 - Seguridad: SSH y Firewall (UFW)

Este documento detalla la configuración del firewall UFW (Uncomplicated Firewall) para proteger los accesos al servidor, limitando la exposición a servicios innecesarios y garantizando la seguridad del acceso remoto.

## 1. Configuración de las reglas básicas

Por seguridad, la política predeterminada debe denegar todo el tráfico entrante y permitir todo el tráfico saliente.

```bash
# Denegar todo el tráfico entrante
sudo ufw default deny incoming

# Permitir todo el tráfico saliente
sudo ufw default allow outgoing
```

## 2. Apertura de puertos necesarios

Permitir únicamente los servicios necesarios para el funcionamiento del servidor:

```bash
# Permitir acceso SSH (Puerto 22)
sudo ufw allow 22/tcp

# Permitir tráfico web HTTP
sudo ufw allow 80/tcp

# Permitir tráfico web HTTPS
sudo ufw allow 443/tcp
```

## 3. Activación del firewall

Activar el firewall y aplicar las reglas configuradas:

```bash
sudo ufw enable
```

## 4. Verificación de la configuración

Comprobar el estado del firewall y las reglas aplicadas:

```bash
sudo ufw status verbose
```

## 5. Resultado esperado

Tras la configuración, el servidor únicamente aceptará conexiones entrantes a través de:

- Puerto **22/TCP** para acceso remoto mediante SSH.
- Puerto **80/TCP** para tráfico web HTTP.
- Puerto **443/TCP** para tráfico web HTTPS.

Todo el resto del tráfico entrante será bloqueado automáticamente por el firewall.