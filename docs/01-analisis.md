# 01 - Análisis de Requisitos

Este documento define las necesidades técnicas y operativas de la PYME, sirviendo como punto de partida para el diseño, despliegue y mantenimiento de la nueva infraestructura tecnológica.

## 1. Perfil del Proyecto

La empresa requiere una infraestructura informática robusta, segura y fácil de administrar para alojar sus aplicaciones internas y gestionar su presencia digital. El entorno tecnológico seleccionado se basa en un stack LAMP sobre una distribución Ubuntu Server.

## 2. Requisitos Funcionales

- **Servicio Web:** Implementación de Apache 2.4 capaz de procesar contenido dinámico mediante PHP 8.1.
- **Gestión de Datos:** Despliegue de MariaDB para garantizar la persistencia y gestión de datos relacionales.
- **Seguridad:** Implementación de firewall mediante UFW y configuración de acceso remoto seguro a través de SSH.
- **Monitorización:** Sistema de supervisión en tiempo real de los recursos del servidor mediante Netdata.
- **Protección de Datos:** Automatización de copias de seguridad diarias para minimizar el riesgo de pérdida de información crítica.

## 3. Requisitos No Funcionales

- **Disponibilidad:** El sistema debe garantizar un alto nivel de disponibilidad mediante una configuración estable y fiable de los servicios.
- **Mantenibilidad:** La documentación técnica debe ser clara y completa, permitiendo que cualquier administrador pueda asumir la gestión del sistema.
- **Escalabilidad:** La infraestructura debe permitir el crecimiento futuro de los servicios sin requerir modificaciones significativas en la arquitectura.
- **Seguridad:** Los servicios desplegados deben seguir buenas prácticas de seguridad para reducir la superficie de ataque.

## 4. Análisis de Riesgos

### Riesgo 1: Ataques de fuerza bruta o intentos de intrusión

**Impacto:** Acceso no autorizado al servidor o a los servicios corporativos.

**Mitigación:** Configuración estricta del firewall, gestión segura de credenciales y limitación de accesos únicamente a los puertos necesarios.

### Riesgo 2: Pérdida de datos por fallo físico o error humano

**Impacto:** Interrupción del servicio y pérdida de información empresarial.

**Mitigación:** Implementación de copias de seguridad automatizadas con rotación y retención de 30 días.

---

> **Objetivo Final:** Diseñar e implantar una plataforma estable, segura y fácilmente administrable que permita a la PYME centrarse en su actividad principal, garantizando la protección de los datos y la supervisión continua de los servicios.