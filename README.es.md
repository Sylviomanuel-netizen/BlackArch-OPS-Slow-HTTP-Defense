![BLACKARCH OPS | Defensa contra HTTP lento](banner_style_cyberpunk_graphic_dark_red_black_th.png)

<h1 align="center">Defensa contra HTTP lento</h1>
<p align="center"><strong>BLACKARCH OPS | Research &amp; Investigation</strong></p>
<p align="center">
  <a href="https://blackarch.org/"><img alt="BlackArch" src="https://img.shields.io/badge/BlackArch-101015?style=for-the-badge&amp;logo=archlinux&amp;logoColor=E82127"></a>
  <a href="https://archlinux.org/"><img alt="Arch Linux" src="https://img.shields.io/badge/Arch_Linux-101015?style=for-the-badge&amp;logo=archlinux&amp;logoColor=E82127"></a>
  <img alt="HTTP" src="https://img.shields.io/badge/HTTP-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48Y2lyY2xlIGN4PSIxMiIgY3k9IjUiIHI9IjMiLz48Y2lyY2xlIGN4PSI1IiBjeT0iMTkiIHI9IjMiLz48Y2lyY2xlIGN4PSIxOSIgY3k9IjE5IiByPSIzIi8%2BPHBhdGggZD0iTTEwIDggNiAxNm04LTggNCA4TTggMTloOCIvPjwvc3ZnPg%3D%3D">
  <img alt="Defensa" src="https://img.shields.io/badge/Defensa-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMTIgMmw5IDR2NmMwIDUtNCA4LTkgMTAtNS0yLTktNS05LTEwVjZ6TTggMTJsMyAzIDUtNiIvPjwvc3ZnPg%3D%3D">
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

## Referencia técnica

| Indicador | Medición | Interpretación defensiva |
|:---|:---|:---|
| **Conexiones pendientes de cabeceras** | Cantidad de conexiones que aún no completan las cabeceras HTTP al final de cada minuto | Un aumento sostenido puede indicar presión sobre las conexiones; contrasta con clientes legítimos. |
| **Tiempos de espera agotados** | Número de tiempos de espera de lectura de cabeceras durante el minuto | Un incremento puede reflejar solicitudes lentas o interrumpidas, no necesariamente un ataque. |
| **Solicitudes completadas** | Número de solicitudes finalizadas durante el minuto | Una caída simultánea puede indicar problemas de capacidad; correlaciona con latencia y salud del servidor. |
| **Recuperación** | Se infiere cuando los otros indicadores regresan hacia el nivel de referencia | Apoya una interpretación de recuperación, pero **no** es una columna independiente del CSV. |

### Interpretación de la muestra sintética

| Intervalo (UTC) | Cabeceras pendientes | Solicitudes completadas | Tiempos de espera |
|:---|---:|---:|---:|
| **12:00–12:01 / Referencia** | 4–5 | 216–220 | 0–1 |
| **12:02 / Intervalo anómalo** | 95 | 64 | 32 |
| **12:03 / Retorno a la referencia** | 7 | 208 | 2 |

Las conexiones pendientes son una **medición puntual**, mientras que las solicitudes completadas y los tiempos de espera son **conteos por minuto**. No deben sumarse ni interpretarse como métricas equivalentes. Los cuatro registros son sintéticos e ilustrativos, no demuestran un incidente real.

## Lista de revisión defensiva

1. **Establece el contexto.** Compara los mismos intervalos en el proxy inverso, servidor HTTP y aplicación; revisa errores, latencia y cargas de archivos legítimas.
2. **Correlaciona señales.** Comprueba si aumentan las cabeceras pendientes y los tiempos de espera mientras disminuyen las solicitudes completadas. Considera redes lentas, saturación y direcciones compartidas.
3. **Valida las mitigaciones.** Prueba límites de conexión y tiempos de lectura en un entorno controlado. Mide el efecto sobre el tráfico legítimo y conserva un plan de reversión.

> **Límite de la evidencia:** La telemetría por sí sola no identifica responsables, herramientas, intenciones ni causas raíz. Una anomalía es una pista de investigación hasta contar con evidencia corroborada.

## Alcance y cierre

Este repositorio presenta un **procedimiento defensivo con datos sintéticos**, no un ataque en vivo, una detección validada en producción ni una atribución. Prioriza referencias medidas, observaciones reproducibles y controles reversibles.

**BLACKARCH OPS | Observar. Correlacionar. Validar. Preservar.**

[Perfil BLACKARCH OPS](https://github.com/Sylviomanuel-netizen) · [Referencia Dotfiles](https://github.com/Sylviomanuel-netizen/BlackArch-OPS-Dotfiles) · [English](README.md)
