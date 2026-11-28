![BLACKARCH OPS | Defensa contra HTTP lento](assets/banner.png)

<h1 align="center">Defensa contra HTTP lento</h1>
<p align="center"><strong>BLACKARCH OPS | Research &amp; Investigation</strong></p>
<p align="center">
<a href="https://blackarch.org/"><img alt="Plataforma: BlackArch" src="https://img.shields.io/badge/Plataforma-BlackArch-B31724?style=for-the-badge&amp;labelColor=101015&amp;logo=linux&amp;logoColor=white"></a>
<a href="https://archlinux.org/"><img alt="Plataforma: Arch Linux" src="https://img.shields.io/badge/Plataforma-Arch%20Linux-1793D1?style=for-the-badge&amp;labelColor=101015&amp;logo=archlinux&amp;logoColor=white"></a>
<img alt="Protocolo: HTTP" src="https://img.shields.io/badge/Protocolo-HTTP-B31724?style=for-the-badge&amp;labelColor=101015">
<img alt="Enfoque: Defensa" src="https://img.shields.io/badge/Enfoque-Defensa-B31724?style=for-the-badge&amp;labelColor=101015">
</p>

[English](README.md)

Guía defensiva para detectar e investigar tráfico HTTP lento con telemetría sintética.

## Analizar la evidencia

Abre la [telemetría sintética](examples/telemetry.csv). Cada fila representa un minuto. Las conexiones se cuentan al final del minuto. Las solicitudes completadas y los tiempos de espera agotados se cuentan durante el minuto.

1. Usa las dos primeras filas como referencia.
2. Compara la tercera fila. Aumentan las conexiones pendientes de cabeceras y los tiempos de espera agotados, mientras caen las solicitudes completadas. Revisa el estado del proxy y del servidor de origen para distinguir clientes lentos de un problema general del servicio.
3. Compara la última fila. Los indicadores regresan cerca del nivel de referencia. Esta muestra ayuda a priorizar la investigación, pero no identifica una herramienta ni un responsable.

## Evaluar los controles

- Revisa los tiempos de espera de lectura de cabeceras y cuerpos. Usa datos de clientes legítimos y considera las rutas de carga de archivos grandes.
- Evalúa los límites de conexiones simultáneas y considera que varios clientes pueden compartir una dirección pública.
- Durante un cambio gradual, compara los tiempos de espera agotados, las solicitudes completadas, las cargas exitosas y la latencia. Revierte el cambio si empeora el tráfico legítimo.
