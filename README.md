# Proyecto FOTONAS

Servidor NAS y nube privada diseñada a medida para el estudio fotográfico unipersonal de **Clara Martí** (Módulo: Proyecto Intermodular I - 1º ASIR).

## Elevator Pitch

Los fotógrafos autónomos manejan cientos de gigabytes en archivos RAW y sufren el riesgo constante de perder sesiones completas por fallos en discos externos, además de perder horas enviando galerías pesadas a clientes mediante enlaces que caducan. **FOTONAS** soluciona este problema desplegando un servidor NAS propio en el estudio con almacenamiento redundante, acceso rápido en red local y una nube privada segura accesible desde cualquier lugar sin pagar cuotas mensuales a terceros.

## Producto Mínimo Viable (MVP v1.0)

Funcionalidades imprescindibles (`Must-have`) que se desplegarán en la primera versión operativa del servidor:

- **Despliegue base NAS y almacenamiento redundante:** Instalación de `TrueNAS`, configuración de volúmenes con tolerancia a fallos (`RAID 1/5`) y jerarquía de carpetas para archivos RAW.
- **Compartición de recursos en red local (LAN):** Configuración de `Samba (SMB)` e IP estática en el servidor para editar directamente desde el PC del estudio.
- **Acceso remoto seguro mediante VPN:** Túnel cifrado con `WireGuard` para conectarse desde fuera como si se estuviera en la red local.
- **Copias de seguridad automáticas:** Programación de backups periódicos con `cron` y `rsync`, junto con `snapshots` para recuperar archivos borrados por error.
- **Interfaz web y enlaces seguros:** Despliegue de `Nextcloud` con certificado SSL (`HTTPS`) y `DDNS` para entregar reportajes mediante enlaces con contraseña.

## Mejoras Futuras (Nice-to-have)

- **Monitorización:** Avisos automáticos por correo o Telegram ante fallos de disco o errores en las copias de seguridad.
- **Protección eléctrica:** Integración con SAI (`UPS`) para apagado seguro ante cortes de luz.
- **Personalización:** Adaptación visual de Nextcloud con el logotipo del estudio, modo oscuro y marcas de agua automáticas.

## Seguimiento Ágil (Kanban)

Puedes consultar la planificación de tareas, las historias de usuario y los criterios de aceptación en nuestro tablero oficial:

- [Ver Tablero Kanban de FOTONAS en Trello](https://trello.com/b/1Uz9RytC/fotonas-tablero-kanban)
