# Entregable 4 · evaluación de partidas en validación (`valid_v1`)

**Qué es.** El D3 y el D4 juegan partidas completas con los 15 secretos de validación
(`finetune/data/split.json`). El montaje es el mismo que en `test_v1`: mismo controlador,
motor, prompts, presupuesto y temperatura 0. Los dos sistemas corrieron en paralelo, cada uno
contra su servidor (`scripts/servers_d4.sh`). La corrida es del 29-11-2026 y se hizo después
de elegir el adaptador; el adaptador no se cambió después.

**Por qué.** Los cuatro secretos que el D4 gana en prueba (Morgana, Thresh, Ashe y Soraka)
salen de la traza de prueba del D3, que se diagnosticó para diseñar la ronda 2. Además, cinco
entradas de esa traza se usaron para vigilar la ronda 1 (`BITACORA.md`, punto 6). Esta
evaluación mide el D4 con secretos cuyas partidas completas nadie diagnosticó.

**Qué tanto se usaron antes estos secretos.** Ninguno está en los datos de entrenamiento:
los 128 de entrenamiento, los 15 de validación y los 30 de prueba no se cruzan. Sí se usaron
de forma automática en dos lugares:

- Entradas del Selector sacadas de partidas del D3 con estos secretos
  (`d3_valid_trace`, `valid_probe_cases.json`), en la prueba de prompting y en la regla fija
  que elige el punto de control (`select_checkpoint.py`).
- La pérdida de validación.

Nadie revisó sus partidas completas para decidir nada. Por eso esta evaluación es más limpia
que la de prueba, pero no es una prueba ciega.

```bash
scripts/servers_d4.sh
.venv-ft/bin/python -m agents_d4.evaluate --run-id valid_v1 --split valid --system d3   # en paralelo con:
.venv-ft/bin/python -m agents_d4.evaluate --run-id valid_v1 --split valid --system d4
```

Trazas en `results/d4/runs/valid_v1/`, registros en `results/d4/logs/games_*_valid_v1.log`
y métricas (las mismas funciones que `test_v1`) en `results/d4/summary_valid_v1.json`.

## Partidas

| Sistema | Resueltas | Intentos incompatibles (estricta) | Paros | Jugadas por partida resuelta | Llamadas/partida | s modelo/partida |
|---|---:|---:|---:|---:|---:|---:|
| D3 · tres agentes (LoRA común) | 13/15 | 10,0 % (3/30) | 2 | 3,23 | 42,9 | 115,0 |
| **D4 · Selector con adaptador propio** | **14/15** | **6,7 % (2/30)** | **1** | **3,07** | **36,0** | **107,9** |

- **D3 → D4:** gana 1 partida (Shyvana) y pierde 0. El McNemar exacto da p = 1,0 (n = 15). Con
  una sola partida discordante, la diferencia **no es significativa**: en validación los dos
  sistemas quedan prácticamente empatados en partidas resueltas.
- **Dirección:** el D4 iguala o mejora al D3 en cada métrica. Se detiene una vez menos, hace
  menos intentos incompatibles y usa 16 % menos llamadas. En jugadas, gana una en Kha'Zix y otra
  en Twisted Fate, y no pierde ninguna partida que el D3 resolviera.
- **Errores de protocolo:** 45 en el D3 y 0 en el D4. Los 45 son del Verificador del D3 en
  Corki, que insiste en `revisar_selector` después de agotar los rechazos.

## Fallos

| Secreto | D3 | D4 | Qué pasa |
|---|---|---|---|
| Shyvana | ✘ `call_limit` (Aatrox, Diana) | ✔ 3 jugadas | Hay un amarillo de subconjunto: posiciones `[["Jungle","Middle"]]` y Shyvana es sólo Jungle. El Selector del D3 la descarta 8 veces (`x positions`) y el del D4 la conserva. Es el error diagnosticado en prueba, y aquí se corrige con un secreto nuevo. |
| Corki | ✘ `call_limit` (Aatrox) | ✘ `call_limit` (Aatrox, Viktor) | En el turno 2, el **Verificador**, que es el mismo adaptador del D3 en ambos sistemas, rechaza a Corki, que sí cumple: lee el gris `Manaless` como «verde que exige Manaless». En el D3 se queda repitiendo ese rechazo hasta el límite. En el D4 se aprueba Viktor, y en el turno 3 el **Selector del D4** descarta a Corki 9 veces por `regions`. El amarillo es `[["Piltover","Zaun"]]` y Corki es `Bandle City, Piltover`: comparte un valor y tiene otro que no está en la lista. Es un amarillo de **solapamiento parcial**, una forma distinta a las de un valor y de subconjunto con que se entrenó la ronda 2. |

## Selector dentro de las partidas

Se cuentan las páginas del Selector en que el secreto aparece y cumple el estado que entregó
Memoria, según las reglas de `agents_d3.state.violations`. Los dos sistemas no recorren las
mismas páginas, porque cada partida toma su propio camino. Las cifras son descriptivas.

| | D3 | D4 |
|---|---:|---:|
| Páginas con el secreto compatible | 63 | 56 |
| …lo descarta | 19 | 16 |
| …con algún amarillo en el estado | 22 | 19 |
| …lo descarta bajo amarillo | **13** | **9** |

Descartes del D3 por campo:

- Shyvana, `positions` (subconjunto): 8.
- Kha'Zix, `release_year`: 6.
- Zaahen, `species`: 3.
- Illaoi, `species [["Human"]]` (un valor): 1.
- Twisted Fate, `positions [["Middle"]]` (un valor): 1.

Descartes del D4 por campo:

- Corki, `regions` (solapamiento parcial): 9.
- Kha'Zix, `release_year`: 3.
- Orianna, `release_year` sin ninguna pista de año: 1.
- Twisted Fate, `release_year`: 2 (turno 1 sin pista de año; turno 2 con `lt 2013`, y Twisted Fate es de 2009).
- Vayne, `release_year` sin pista de año: 1.

El D4 ya no descarta por amarillos de un valor ni de subconjunto, que eran el objetivo del
ajuste. Quedan dos errores:

- **Amarillos de solapamiento parcial.** Aparecen por primera vez aquí.
- **Año.** Hay 7 descartes por `release_year` que el estado no justifica, en 4 secretos; 3 de
  ellos son en el turno 1, sin ninguna pista de año. Es el mismo tipo de fallo que Morgana en
  prueba (`FALLOS_D4.md`). En validación no le costó ninguna partida: en un turno posterior el
  Selector conservó al secreto (Kha'Zix, Orianna, Twisted Fate y Vayne).
