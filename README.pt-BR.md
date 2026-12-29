# Planejador de Mobilidade a Pé e de Bicicleta · ARA 6091

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6091/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6091/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planejador de Mobilidade a Pé e de Bicicleta logo">

**Mapa de calçadas, ciclovias e travessias.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Mapa de calçadas, ciclovias e travessias. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Mapeie a travessia que você realmente usa no horário de pico: tempo do semáforo, rampas e visibilidade importam mais que uma linha bonita num mapa genérico.
- Uma calçada vale pelo seu metro mais estreito: anote postes, carros estacionados e placas quebradas onde cadeira de rodas ou carrinho não passa.
- Ciclovias terminam de repente em muitas cidades: marque onde a pintura acaba e qual rua calma continua o trajeto.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus trajetos ou sua casa é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:60910> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Trechos a mapear (calçadas, ciclovias, travessias)** = `64.0`
- **Já mapeados** = `18.0`
- **Mapeados por semana** = `3.0`
- **Semanas de mapeamento** = `12.0`

Saídas:

- **Falta mapear**: `46.0`
- **Necessário por semana**: `3.83`
- **Projeção de mapeados**: `54.0`
- **Progresso até aqui (%)**: `28.12`

```console
$ ./bin/ara6091 demo
Walking & Cycling Mobility Planner
{"agent":"ara6091","name":"Walking & Cycling Mobility Planner","inputs":[64.0,18.0,3.0,12.0],"result":[46.0,3.83,54.0,28.12]}
$ ./bin/ara6091 calculate 64.0 18.0 3.0 12.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | UI web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara6091","port":60910}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → JSON de resultado |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus vizinhos, sua casa e suas notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e nenhum dado de vizinhos ou da sua casa é enviado a lugar nenhum. Não substitui profissional habilitado nem serviços de emergência e não dá recomendação personalizada de saúde ou segurança. Saúde e emergência são só educativos: em emergência, ligue para os serviços de emergência. Uma calçada vale pelo seu metro mais estreito: anote postes, carros estacionados e placas quebradas onde cadeira de rodas ou carrinho não passa.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
