# Planificador de Movilidad a Pie y en Bicicleta · ARA 6091

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6091/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6091/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planificador de Movilidad a Pie y en Bicicleta logo">

**Mapa de aceras, ciclovías y cruces.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Mapa de aceras, ciclovías y cruces. La demo es offline y determinística: misma entrada, misma salida, siempre.

- Mapea el cruce que realmente usas en hora pico: el tiempo del semáforo, las rampas y la visibilidad importan más que una línea bonita en un mapa genérico.
- Una acera vale por su metro más estrecho: anota postes, coches estacionados y baldosas rotas donde no pasa una silla de ruedas o un cochecito.
- Las ciclovías terminan de golpe en muchas ciudades: marca dónde acaba la pintura y qué calle tranquila continúa la ruta.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tus rutas o tu casa se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:60910> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinística)

Entradas (ver `exemplo/entrada.json`):

- **Tramos por mapear (aceras, ciclovías, cruces)** = `64.0`
- **Ya mapeados** = `18.0`
- **Mapeados por semana** = `3.0`
- **Semanas de mapeo** = `12.0`

Salidas:

- **Falta mapear**: `46.0`
- **Necesario por semana**: `3.83`
- **Proyección de mapeados**: `54.0`
- **Progreso hasta aquí (%)**: `28.12`

```console
$ ./bin/ara6091 demo
Walking & Cycling Mobility Planner
{"agent":"ara6091","name":"Walking & Cycling Mobility Planner","inputs":[64.0,18.0,3.0,12.0],"result":[46.0,3.83,54.0,28.12]}
$ ./bin/ara6091 calculate 64.0 18.0 3.0 12.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | UI web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara6091","port":60910}` |
| `GET /api/demo` | Demo determinística en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → JSON de resultado |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus vecinos, tu casa y tus notas nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo y ningún dato de vecinos o de tu casa se envía a ningún lugar. No reemplaza a un profesional calificado ni a los servicios de emergencia y no da recomendación personalizada de salud o seguridad. Salud y emergencia son solo educativos: en una emergencia, llama a los servicios de emergencia. Una acera vale por su metro más estrecho: anota postes, coches estacionados y baldosas rotas donde no pasa una silla de ruedas o un cochecito.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinístico), la demo, diff del gráfico y compilación limpia.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
