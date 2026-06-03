Aquí tienes el archivo **listo para copiar y pegar**. He añadido las comillas **solamente para que el programa las interprete y lo formatee**, pero no es que formen parte de la configuración técnica:

```markdown
# 04.6 - Balanceador de Carga (HAProxy)

Para mejorar la disponibilidad y distribuir el tráfico, implementamos HAProxy como balanceador de carga.

## 1. Instalación
```bash
sudo apt update
sudo apt install haproxy -y
```

## 2. Configuración (Editar /etc/haproxy/haproxy.cfg)
```
frontend http_front
   bind *:80
   default_backend web_servers

backend web_servers
   balance roundrobin
   server web1 127.0.0.1:80 check
```

## 3. Activación
```bash
sudo systemctl restart haproxy
sudo systemctl enable haproxy