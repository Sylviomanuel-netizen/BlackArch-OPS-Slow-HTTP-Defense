![BLACKARCH OPS | Defensa contra HTTP lento](banner_style_cyberpunk_graphic_dark_red_black_th.png)

<h1 align="center">Defensa contra HTTP lento</h1>
<p align="center"><strong>BLACKARCH OPS | Research &amp; Investigation</strong></p>
<p align="center">
  <a href="https://blackarch.org/"><img alt="BlackArch" src="https://img.shields.io/badge/BlackArch-101015?style=for-the-badge&amp;logo=archlinux&amp;logoColor=E82127"></a>
  <a href="https://archlinux.org/"><img alt="Arch Linux" src="https://img.shields.io/badge/Arch_Linux-101015?style=for-the-badge&amp;logo=archlinux&amp;logoColor=E82127"></a>
  <img alt="HTTP" src="https://img.shields.io/badge/HTTP-101015?style=for-the-badge&amp;logoColor=E82127">
  <img alt="Defensa" src="https://img.shields.io/badge/Defensa-101015?style=for-the-badge&amp;logoColor=E82127">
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
