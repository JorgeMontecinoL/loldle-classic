# LoLdle Classic — seguimiento de restricciones con un modelo de 3B

## Entregable 4 · fine-tuning del agente Selector

El D4 conserva el sistema de tres agentes del D3 y cambia **sólo los pesos del Selector**:
un adaptador LoRA propio, entrenado con páginas del roster etiquetadas por las reglas del
juego, contra el error que las trazas del D3 mostraron (descartar al secreto bajo pistas
amarillas de un valor). Memoria y Verificador siguen con el adaptador del D3. En los 30
secretos de prueba, reproducidos en este repositorio: **D4 29/30** frente a D3 25/30, D2 14/30
y D1 2/30 (control por reglas 30/30); intentos incompatibles 12,7 % frente a 15,4 %;
36,6 frente a 45,5 llamadas por partida. McNemar D3 → D4: 4 a 0, p = 0,125.
En los 15 secretos de validación, cuyas partidas no se diagnosticaron, el D4 sigue
arriba por menos: **D4 14/15** frente a D3 13/15 (1 a 0, p = 1,0), con 36,0 frente a 42,9 llamadas
([results/d4/RESULTADOS_valid_v1.md](results/d4/RESULTADOS_valid_v1.md)).

- Adaptador: <https://huggingface.co/MatiasCaamano/loldle-d4-selector-lora> (verificado:
  `results/d4/hf_verify.json`).
- Documentación, datos, entrenamiento, resultados y cómo reproducir: [agents_d4/README.md](agents_d4/README.md).
- Fallos y degradaciones del D4: [results/d4/FALLOS_D4.md](results/d4/FALLOS_D4.md).
- Decisiones de desarrollo, en orden: [results/d4/BITACORA.md](results/d4/BITACORA.md).
- Prompt de cada agente: [agents_d4/prompts/](agents_d4/prompts/) (`memoria.txt`, `selector.txt`, `verificador.txt`).
  La carpeta trae además `selector_amarillo.txt`, el ejemplo resuelto de amarillos de la prueba de prompting
  previa al ajuste (`scripts/d4_prompt_test.sh`); el D4 no lo usa.
- Trazas: `results/d4/runs/test_v1/` (prueba) y `results/d4/runs/valid_v1/` (validación).

```bash
scripts/demo_d4.sh                    # demo: http://127.0.0.1:8767 (requiere .venv-ft, ver agents_d4/README.md)
```

### Video del Entregable 4

**[Ver el video (2:08, sin audio)](docs/d4/videoD4.mp4)** · archivo en el repositorio: [`docs/d4/videoD4.mp4`](docs/d4/videoD4.mp4).

Grabado de la interfaz real (`scripts/demo_d4.sh`, con el diseño actual) el 25-11-2026, en una sola toma: el Selector base, el del D3 y el del D4 con la misma
entrada del D3 (Ashe); Thresh en vivo, D3 contra D4 (D3 se detiene por límite de llamadas, D4 acierta en 3 intentos);
la traza guardada de Samira (falla de Memoria que el D4 no corrige) y la tabla de resultados. Los tramos largos van
acelerados (×4 Selector, ×6 D3, ×3 D4, ×2 traza de Samira) y así lo indica el rótulo en pantalla. Guion: [results/d4/VIDEO.md](results/d4/VIDEO.md).

---

## Entregable 3 · sistema de agentes

La continuación encapsula el trabajo del Entregable 2 en **Memoria, Selector y
Verificador**, tres agentes con el mismo Ministral 3B y los mismos pesos: un
adaptador LoRA común entrenado para los tres roles. Memoria conserva lo revelado,
el Selector busca en el roster de a 25 filas con un veredicto por fila y el
Verificador revisa cada jugada antes de gastar un intento. Ninguna herramienta hace
la deducción. En prueba (30 objetivos) resuelve **25/30**, frente a 2/30 de la
referencia directa (el mismo modelo sin ajuste LoRA; el D2 midió 1/30 con esa
configuración, la diferencia es Samira) y 14/30 de la solución del D2; las ablaciones
y los fallos están documentados.

Para correr la demo: macOS con Apple Silicon y `uv`, desde la raíz del repositorio.

```bash
uv venv .venv-ft --python 3.12        # omitir si ya existe el entorno del D2
uv pip install --python .venv-ft/bin/python -r agents_d3/requirements.txt
# Una sola vez: bajar los pesos (2,78 GB) antes, porque el script espera 120 s al servidor.
.venv-ft/bin/python -c "from huggingface_hub import snapshot_download; snapshot_download('mlx-community/Ministral-3-3B-Instruct-2512-4bit')"
scripts/demo_d3.sh                    # http://127.0.0.1:8766
```

Documentación: [agents_d3/README.md](agents_d3/README.md) (continuidad, desviaciones,
evaluación y trazas). Grafo, contratos y técnicas:
[docs/d3/ARQUITECTURA.md](docs/d3/ARQUITECTURA.md). Prompts de cada agente:
[agents_d3/prompts/](agents_d3/prompts/). Trazas: [results/d3/raw/](results/d3/raw/).
Resultados: [results/d3/ANALISIS_D3.md](results/d3/ANALISIS_D3.md).

### Video del Entregable 3

**[Ver el video (2:12, sin audio)](https://cdn.jsdelivr.net/gh/JorgeMontecinoL/loldle-classic@ed0d3a3/docs/d3/videoD3.mp4)**
· archivo en el repositorio: [`docs/d3/videoD3.mp4`](docs/d3/videoD3.mp4).

Una sola toma de la app de `scripts/demo_d3.sh` (`http://127.0.0.1:8766`), con los
pesos de `results/d3/selection.json` (`paginas`): 0:06–1:20 partida en vivo con
Mordekaiser; 1:20–1:34 el D2 sobre el mismo objetivo; 1:42–2:09 la traza guardada
de Samira, rotulada como tal. Muestra dos cosas:

1. **Partida en vivo, objetivo Mordekaiser** (conjunto de prueba), con «Comparar con:
   D2 · fine-tuning LoRA» y «Jugar comparación en vivo». Se ven el agente activo en el
   grafo, cada mensaje entre agentes (Memoria `entregar_estado`, Selector `listar` por
   página de 25 filas, Verificador `ver_atributos` y `aprobar`), el estado que escribe
   Memoria y la respuesta más reciente. Los agentes resuelven en **3 jugadas** (Aatrox,
   Darius, Mordekaiser) con 30 llamadas, 0 devoluciones y 74,0 s de modelo. Después, la
   solución del D2 juega el mismo objetivo y no lo resuelve en 10 jugadas (repite Garen).
2. **Caso de fallo, «Ver fallo · paginas/full · Samira»**: reproduce la traza guardada de
   la evaluación de prueba (rotulada «TRAZA GUARDADA · no es una ejecución en vivo»; no
   llama al modelo y se anima más rápido que el original). Samira queda sin resolver tras
   2 jugadas (Aatrox, Kai'Sa), 82 llamadas, 1 devolución y 147,2 s de modelo: en el
   tercer turno Memoria encadena 60 errores de protocolo y la partida se detiene por
   `call_limit` (60 llamadas por turno).

**Trazas.** El fallo es el registro `target == "Samira"` de
[`results/d3/raw/test_paginas_full.json.gz`](results/d3/raw/test_paginas_full.json.gz).
La partida en vivo del video no se versionó (la app la guarda en `results/d3/app_runs/`
del equipo que la grabó); su equivalente en el repositorio es el registro
`target == "Mordekaiser"` del mismo archivo, con las mismas 3 jugadas y 30 llamadas
(63,8 s de modelo: sólo cambian las latencias). El D2 sobre Mordekaiser está en
[`results/d3/raw/test_lora_d2_lora.json.gz`](results/d3/raw/test_lora_d2_lora.json.gz).

**Fallos del sistema.** Los 5 paros de la prueba terminan al agotar 60 llamadas en un
turno. En cuatro (Morgana, Thresh, Ashe, Soraka) Memoria entrega un estado equivalente
al público, pero el Selector descarta al secreto en todas las pasadas; en Samira, el
caso del video, el fallo es de Memoria.

**Repetirlo.** Con la demo arriba, escribir `Mordekaiser` en «Objetivo compartido», dejar
«Comparar con» en «D2 · fine-tuning LoRA» y pulsar «Jugar comparación en vivo»; al
terminar, bajar a «Evaluación guardada» y pulsar «Ver fallo · paginas/full · Samira».

**Evaluación de prueba.** `scripts/eval_d3.sh test` ejecuta el protocolo congelado (8
configuraciones sobre los 30 objetivos) contra el modelo base servido en el puerto
8083 (ver [agents_d3/README.md](agents_d3/README.md#evaluación-reproducible)). Como
reanuda desde `results/d3/raw/`, que ya está completo, no vuelve a jugar; repetirlo
desde cero exige mover antes esas trazas (`mv results/d3/raw results/d3/raw_original`).

---

Lo que sigue documenta el Entregable 2 y se conserva por continuidad.

Inteligencia Artificial Generativa (580694). **Entregable 2**: la intervención contra
el fallo diagnosticado en el Entregable 1, funcionando de punta a punta y medida
contra el baseline de prompting directo sobre las mismas entradas.

**En una línea:** un fine-tuning LoRA de `ministral-3-3b-instruct-2512` que obliga al
modelo a escribir lo que ya sabe antes de jugar pasa de **1/30 a 14/30** partidas
resueltas con los mismos pesos (p = 0,001), y el mismo modelo, con una consulta al
roster que ejecuta su propio estado, resuelve **30/30**.

## Qué mostró el video del Entregable 2

`scripts/demo.sh` levanta la app del **pipeline en vivo** (`http://127.0.0.1:8765`),
que juega cada partida con dos variantes lado a lado, sobre la misma entrada:

| Columna | Modelo | Qué recibe el juego |
|---|---|---|
| **Baseline** · prompting directo | `ministral-3-3b-instruct-2512`, MLX 4-bit, sin ajuste | la respuesta completa, como en el Entregable 1 |
| **Solución** · fine-tuning LoRA | los mismos pesos + el adaptador de `finetune/adapters/final/` | sólo la última línea de la respuesta |

Cada columna ilumina las etapas del pipeline a medida que ocurren —**Historial →
Prompt → Modelo → Parser → Verificador → Juego**, y el feedback vuelve al historial—
y muestra el tablero de fichas, lo que el juego ya reveló y cuántos campeones siguen
siendo compatibles. En la columna de la solución además aparece lo que el modelo
escribe antes de jugar: su línea de estado (**Sé:**) y su lista de **compatibles**,
marcadas con ✓ o ✗ contra el motor del juego.

Nada está simulado. La app ejecuta `play_game` del propio notebook del Entregable 1
contra servidores de modelo reales y se engancha a los dos puntos de extensión que el
notebook ya expone (`query_model` y `show_event`). Cada partida queda registrada en
`results/d2/app_runs/` con, en cada turno, la respuesta completa del modelo
(`model_output`, que en el fine-tuning incluye las líneas `Sé:` y `Compatibles:`) y
lo que recibió el juego (`raw_response`), así lo que se ve en pantalla se puede rastrear
hasta el repositorio. Los registros anteriores a las 21:46 del 29 de septiembre sólo
guardan `raw_response`: en el fine-tuning, la jugada sin las dos líneas previas.

El botón **Sortear** elige al azar uno de los 30 objetivos de prueba y **Serie al azar
de 7** sortea siete distintos; ambos muestran la semilla, y ninguno de esos 30 fue
campeón secreto en los datos de entrenamiento. La app indica la procedencia de
cualquier campeón elegido a mano (prueba, validación o entrenamiento). El control
**Didáctico / Tiempo real** sólo espacia la animación entre etapas; las llamadas al
modelo y sus latencias son las reales.

### La toma del video del Entregable 2

Una sola toma, sin cortes (2:03), de **Serie al azar de 7**: siete objetivos distintos
entre los 30 de prueba, jugados uno tras otro con las dos variantes. La primera partida
va en ritmo **Didáctico**, para seguir el pipeline etapa por etapa, y las otras seis en
**Tiempo real**. Un marcador fijo acumula, para cada variante, las partidas resueltas y
el fallo diagnosticado en el Entregable 1: la fracción de intentos que violan lo
revelado, calculada como en el notebook. Al final se muestra la evidencia de los 30
objetivos.

La serie salió de un sorteo al azar (semilla 1656000) en una primera toma, grabada a
las 17:24 del 29 de septiembre. Esa toma no guardaba en el registro la respuesta
completa del fine-tuning, así que se repitió con la misma semilla (`?seed=1656000`)
después de corregirlo; la app lo indica en pantalla («Serie repetida»). Una segunda
repetición se descartó porque el marcador ocupaba dos filas y tapaba la lista de
compatibles. Los registros de las tres están en `results/d2/app_runs/`, con la semilla
`1656000:k/7`: 17:24–17:26, 21:57–21:59 y, la del video, 22:01–22:02.

| Serie del video · semilla 1656000 | Resueltas | Intentos que violan lo revelado |
|---|---|---|
| Baseline | 1/7 | 98% (45 de 46) |
| **Fine-tuning** | **5/7** | **58%** (23 de 40) |

En los 47 turnos del fine-tuning, su línea `Sé:` coincide exactamente con lo que el
juego había revelado, y el 68% de los nombres que lista como compatibles lo son
(`list_quality` de `analyze_d2.py`, sobre los registros de la toma).

Los objetivos fueron Malzahar, Veigar, Lissandra, Pantheon, Mordekaiser, Zoe y Elise.
El baseline sólo resuelve Malzahar. Las dos fallas del fine-tuning son los dos modos
descritos en [Dónde falla la solución](#dónde-falla-la-solución-del-entregable-2-y-por-qué):
Mordekaiser queda atascado repitiendo Garen siete veces, y Pantheon agota los intentos
con jugadas que contradicen lo revelado, sin llegar a atascarse.
Para repetir exactamente esa serie, con la demo arriba, abre
`http://127.0.0.1:8765/?seed=1656000` y pulsa **Serie al azar de 7**; sin `?seed`,
cada sorteo usa una semilla nueva.

**Lo que puede variar entre corridas.** Aun con temperatura 0, las partidas no son
idénticas bit a bit de una corrida a otra: pequeñas diferencias numéricas en el
servidor de modelo (probablemente por la reutilización del caché del prompt) pueden
cambiar alguna elección reñida en los últimos turnos. El fine-tuning repite jugada a
jugada la primera toma en las 7 partidas y la evaluación registrada en 6: Malzahar se
aparta desde el intento 7 y se resuelve, mientras que en la evaluación falló; por eso
figura entre las fallas del panel de evidencia. El baseline varía más en sus jugadas
(coincide jugada a jugada con la evaluación en 1 de las 7), pero su resultado es el
mismo en las 7. En la evaluación, esos mismos 7 objetivos dan 4/7 para el fine-tuning
y 1/7 para el baseline.

## Reproducir la demo del Entregable 2

Requiere un Mac con Apple Silicon (se desarrolló en un M5 Pro de 64 GB), `uv` y
conexión para descargar los pesos una vez (2,78 GB).

```bash
uv venv .venv-ft --python 3.12
uv pip install --python .venv-ft/bin/python mlx-lm matplotlib
scripts/demo.sh
```

`scripts/demo.sh` arranca dos `mlx_lm.server` con los mismos pesos base
(`mlx-community/Ministral-3-3B-Instruct-2512-4bit`) en los puertos 8081 y 8082,
espera a que respondan y abre la app. La variante de la solución pide el adaptador
LoRA en cada petición; el caché de prompt de `mlx_lm.server` está indexado por
modelo y adaptador, así que las dos variantes nunca comparten activaciones.

## La tarea, igual que en el Entregable 1

El modelo juega **LoLdle Classic**: adivinar un campeón secreto de League of Legends
en un máximo de 10 intentos. Recibe en el prompt el roster completo de 173 campeones
con siete atributos (género, posiciones, especie, recurso, alcance, regiones, año) y,
tras cada intento, feedback estilo Wordle por atributo: VERDE (coincidencia exacta),
AMARILLO (parcial en un atributo multivalor), GRIS (sin coincidencia) y ↑/↓ para el año.

Una jugada es correcta cuando es **exactamente el nombre de un campeón del roster**
que **no contradice ninguna restricción ya revelada** ni repite un intento. El prompt,
el roster, el motor de feedback, el checker de restricciones y el parser son los del
notebook `LoLdle_Classic.ipynb`, sin cambios.

**El fallo diagnosticado** en el Entregable 1: el modelo no mantiene el conjunto de
restricciones que el juego ya reveló. Viola lo revelado en más del 95% de sus intentos
—la deducción perfecta viola el 0% y resuelve el 100%— y varios modelos sustituyen la
deducción por recitar el roster en orden alfabético.

## Modelo

**`ministral-3-3b-instruct-2512`** (Mistral, 3B; release 2512), elegido entre los
tres candidatos del Entregable 1 —`exaone-3.5-2.4b-instruct` (2,4B),
`ministral-3-3b-instruct-2512` (3,0B) y `josiefied-qwen2.5-7b-instruct-abliterated-v2`
(7,6B)— porque fue **el único de los tres que superó al azar** con prompting directo
(6/30, p = 0,020; josiefied p = 0,090 y exaone p = 0,602), con menos de la mitad de
los parámetros que josiefied, que además recitaba el roster en el 48% de sus
transiciones. exaone es más pequeño, pero con prompting directo rindió exactamente
como el azar.

Pesos: `mlx-community/Ministral-3-3B-Instruct-2512-4bit` (MLX, cuantización afín de
4 bits, grupo 64), servidos con `mlx_lm.server`. Hardware: MacBook con Apple M5 Pro,
64 GB — el mismo equipo del Entregable 1.

## La intervención: fine-tuning LoRA con respuesta en tres pasos

El modelo ajustado responde en tres líneas, y **al juego sólo llega la última**:

```
Sé: Female · Mana · Ranged · Ionia · 2011
Compatibles: Karma
Karma
```

| Línea | Qué ataca |
|---|---|
| `Sé:` lo confirmado hasta ahora (verdes y rango de año) | el fallo del Entregable 1: no mantener las restricciones reveladas |
| `Compatibles:` los primeros campeones del roster que cumplen todo | la búsqueda en el roster; convierte en un procedimiento filtrado el "recitar el roster" que el Entregable 1 detectó |
| la jugada: el primero de la lista | lo que se evalúa, con el criterio del Entregable 1 |

Los datos de entrenamiento se generan con el propio motor del notebook
(`finetune/make_data.py`): partidas simuladas, cortadas en cada turno, cuya respuesta
objetivo calcula el mismo checker de restricciones que mide las violaciones. La
política que se enseña —jugar el primer campeón compatible en orden del roster—
resuelve 173 de 173 partidas en 3,4 intentos de media. Los 30 objetivos de prueba
del Entregable 1 nunca aparecen como campeón secreto en los datos; otros 15 quedan
para validación.

Entrenamiento: `mlx-lm` 0.31.3, LoRA de rango 16 en los 12 bloques superiores de 26
(11,4 M parámetros entrenables, 0,33% del modelo), lote efectivo 4, en dos rondas:

| Ronda | Datos | Pasos | Tasa | Por qué |
|---|---|---|---|---|
| 1 | 832 turnos simulados | 700 | 2e-5, coseno | formato de tres pasos desde el modelo base |
| 2 | 1.216 turnos, 384 con repeticiones en el historial | 800 | 1,5e-5, coseno | la ronda 1 se atascaba repitiendo jugadas (ver límites) |

~5 horas en total y 22 GB de pico en el M5 Pro. El punto de control final (ronda 2,
paso 800) se eligió **sólo con los 15 objetivos de validación**, con una regla fijada
de antemano (más partidas resueltas; a igualdad, menos violaciones); los 30 de prueba
se jugaron una única vez, con ese modelo. Configuraciones comentadas en
`finetune/lora_config.yaml` y `finetune/lora_config_round2.yaml`; logs en
`finetune/logs/`.

El paso a paso —datos, hiperparámetros, elección del punto de control y cómo usar o
fusionar el modelo ajustado— está en **[finetune/README.md](finetune/README.md)**.

## Resultados del Entregable 2 sobre los 30 objetivos de prueba

Los mismos 30 campeones del Entregable 1 (SEED=777), el mismo motor y el mismo
criterio de corrección para todas las variantes. Detalle completo, pruebas y tablas
por partida en **[results/d2/ANALISIS_D2.md](results/d2/ANALISIS_D2.md)**.

| Variante | Resueltas | Viola lo revelado | Repeticiones | Inválidas | Intentos medios (resueltas) |
|---|---|---|---|---|---|
| Baseline del Entregable 1 · GGUF Q4_K_M en LM Studio | 6/30 | 95,8% | 24% | 10,3% | 5,3 |
| Baseline · MLX 4-bit, los mismos pesos que se ajustaron | 1/30 | 99,1% | 44% | 17,1% | 2,0 |
| **Solución · fine-tuning LoRA** | **14/30** | 69,7% | 41% | 0,5% | 4,0 |
| Variante · fine-tuning + consulta al roster | **30/30** | 55,0% | 0% | 0% | 4,6 |

Comparación pareada (McNemar exacto sobre las partidas en que las variantes difieren):

| | contra el baseline MLX (mismos pesos) | contra el baseline GGUF del Entregable 1 |
|---|---|---|
| Fine-tuning LoRA | 14 a 1 · **p = 0,001** | 11 a 3 · p = 0,057 (no significativo al 5%) |
| Fine-tuning + consulta | 29 a 0 · p = 4·10⁻⁹ | 24 a 0 · p = 1·10⁻⁷ |

Qué cambió dentro del modelo, medido turno a turno contra el motor del juego:

| | Baseline | Fine-tuning LoRA |
|---|---|---|
| Línea `Sé:` idéntica a lo realmente revelado | — (no la escribe) | **97,7%** de los turnos |
| Respuestas que no son un nombre del roster | 17,1% | 0,5% |
| Jugadas que contradicen lo revelado sin ser repeticiones | ~55% | ~29% |

La **variante con consulta al roster** usa el mismo modelo ajustado, pero una
herramienta ejecuta su línea `Sé:` contra el roster y juega el primer campeón que la
cumple. La herramienta nunca recibe el feedback: sólo lo que el modelo dice saber y
los nombres ya jugados. Su resultado es la prueba de dónde está el cuello de botella:
el modelo ya rastrea bien el estado (el fallo del Entregable 1), y lo que le queda
débil es la búsqueda en el roster.

### Estrategias evaluadas

Todas sobre los 15 objetivos de validación, antes de tocar el conjunto de prueba
(tabla completa en el análisis):

| Estrategia | Resueltas | Qué mostró |
|---|---|---|
| Baseline · prompting directo | 2/15 | viola lo revelado en el 98% de los intentos |
| Diagnóstico · baseline con un resumen perfecto de lo revelado en el prompt | 4/15 | aun con el estado dado, viola el 93%: el cuello de botella también es la búsqueda |
| Fine-tuning «sólo nombre» | 0/15 | ~5 tokens supervisados por ejemplo de ~5.500: aprendió el formato pero no la búsqueda, y a mitad de camino inventaba campeones («Melphite»); detenido en el paso 240 |
| Fine-tuning «compatibles + jugada» | 1/15 | aprendió el formato pero su lista no dependía de la partida; detenido en el paso ~140, así que no se comparó a igual presupuesto |
| Fine-tuning de tres pasos · ronda 1 (pasos 100 / 300 / 500 / 700) | 0 · 2 · 6 · 7 /15 | el estado se aprende rápido (53% → 93% exacto); la búsqueda, lento |
| Fine-tuning de tres pasos · ronda 2 (pasos 200 / 400 / 800, **el 800 es el elegido**) | 2 · 6 · 8 /15 | reiniciar la tasa hunde el paso 200; al final, estado exacto en el 99% de los turnos |
| Fine-tuning + consulta al roster | 14/15 | ver Twisted Fate, abajo |

## Dónde falla la solución del Entregable 2, y por qué

**Zac, con el fine-tuning puro** (objetivo de prueba; es el que salió al sortear en la
app). El modelo escribe su estado sin error —`Male · Melee · 2013`— y propone Yasuo,
que lo cumple pero contradice descartes que esa línea no registra. Luego repite Yasuo
siete veces: el bucle de repetición descrito en los límites. De las 16 partidas de
prueba que no resuelve, 13 terminan así, con tres o más repeticiones (Tryndamere:
Garen ×8; Dr. Mundo: Warwick ×8); las otras tres (Samira, Pantheon, Ezreal) fallan
por jugadas que contradicen lo revelado, sin llegar a atascarse.

**Twisted Fate, con la consulta al roster** (objetivo de validación). El estado del
modelo fue correcto los 10 turnos —`Male · Mana · Ranged · 2009`— y aun así no se
resolvió: en 2009 hay muchos campeones masculinos, de maná y a distancia, y sin los
descartes la herramienta los recorre en orden alfabético (Blitzcrank, Corki,
Fiddlesticks, Heimerdinger, Karthus, Ryze, Teemo) y se queda sin intentos antes de
llegar a la T. Es el "recitar el roster" del Entregable 1 reapareciendo, filtrado,
cuando el estado queda incompleto.

Ambas partidas se pueden jugar en la app: Zac con `scripts/demo.sh`, Twisted Fate con
`scripts/demo.sh state-tool`, eligiéndolo en la lista.

## Desviaciones del Entregable 2 respecto del Entregable 1, declaradas

1. **Formato de la respuesta.** El modelo ajustado escribe dos líneas de trabajo
   (`Sé:` y `Compatibles:`) antes de la jugada, y el pipeline envía al juego sólo
   la última línea. El criterio de corrección se aplica a esa jugada sin cambios:
   nombre exacto del roster, sin contradecir lo revelado ni repetir. Hay precedente
   en el propio Entregable 1: `qwen3.5-4b` era un modelo de razonamiento y se evaluó
   sólo su respuesta final, no su `reasoning_content`.
2. **Pila de inferencia.** El Entregable 1 corrió el GGUF Q4_K_M en LM Studio. Un
   GGUF cuantizado no se puede entrenar, así que el Entregable 2 usa los pesos MLX
   4-bit que sí se entrenaron, servidos con `mlx_lm.server`, y **re-mide el baseline
   sobre esos mismos pesos**: baseline y solución difieren sólo en el adaptador.
   El prompt es idéntico token a token (5.246 tokens en el primer turno en ambas
   pilas) y las plantillas de chat sólo difieren en un mensaje de error; aun así,
   el baseline MLX rinde peor que el GGUF (1/30 frente a 6/30), por la cuantización
   (Q4_K_M ≈ 4,8 bits/peso con tensores a 6 bits, frente a 4 bits afín). Se reportan
   ambos.
3. **Tokens de salida.** Se mantiene `max_tokens=64`: la respuesta de tres líneas mide
   33 tokens de mediana y 48 como máximo en los datos de entrenamiento. (El
   Entregable 3 usa hasta 768 tokens por llamada; sus desviaciones están en
   [agents_d3/README.md](agents_d3/README.md#continuidad-con-el-d1-y-el-d2-y-desviaciones-declaradas).)

## Límites conocidos, y por qué ocurren

- **Bucle de repetición bajo decodificación greedy.** Es la causa de casi todas las
  partidas que el fine-tuning puro no resuelve (el 41% de sus jugadas son
  repeticiones). Repetir un campeón no aporta información: el feedback es el mismo,
  el estado no cambia y, a temperatura 0, el modelo vuelve a proponer lo mismo. El
  bucle además se refuerza solo: cada repetición deja otra copia del nombre en el
  contexto y la hace más probable. La ronda 2 añadió 384 historiales con 1–3
  repeticiones y no bastó: en inferencia las cadenas son más largas. Ejemplo en la
  sección anterior (Zac).
- **La búsqueda en el roster sigue siendo el paso débil.** El modelo escribe su
  estado correctamente en más del 90% de los turnos, pero sólo parte de los nombres
  que lista cumplen ese estado: cruzar cinco condiciones contra 173 filas en una
  pasada es lo que menos aprende un 3B con este presupuesto de entrenamiento.
- **El estado registra lo confirmado, no lo descartado.** `Sé:` guarda los verdes y
  el rango de año, pero no los grises; por eso incluso la variante con herramienta
  viola descartes en el 55% de sus jugadas, aunque resuelva todas. Añadir los grises
  alarga la respuesta hasta 94 tokens, por encima del límite de 64. Ejemplo en la
  sección anterior (Twisted Fate).
- **La variante con herramienta excluye lo ya jugado.** La consulta recibe la línea
  `Sé:` del modelo y la lista de campeones ya propuestos, que está a la vista en la
  conversación; nunca recibe el feedback. Ese descarte de repeticiones es trabajo del
  código, y explica parte de su ventaja.
- **Sensibilidad a la cuantización.** Con el mismo prompt, el baseline cae de 6/30
  (GGUF Q4_K_M) a 1/30 (MLX 4-bit). Los resultados son de estos pesos concretos.
- **Tamaño de la evaluación.** 30 objetivos de prueba y 15 de validación: los
  intervalos de confianza son anchos y diferencias de una o dos partidas no son
  significativas.

## Reproducir todo desde cero

Cada paso lee lo que produjo el anterior; los datos y la partición salen de semillas
fijas, así que se regeneran idénticos.

```bash
# 1. Entorno de fine-tuning (MLX, Python 3.12)
uv venv .venv-ft --python 3.12
uv pip install --python .venv-ft/bin/python mlx-lm matplotlib

# 2. Datos (ronda 1 y ronda 2)
python3 finetune/make_data.py --format reasoned
python3 finetune/make_data.py --format reasoned --sample-seed 2027 \
    --noisy-per-target 4 --repeats-per-target 3 --out reasoned_round2
cp finetune/data/reasoned/valid.jsonl finetune/data/reasoned_round2/valid.jsonl

# 3. Entrenamiento (2,2 h y 2,5 h en un M5 Pro)
.venv-ft/bin/python -m mlx_lm lora --config finetune/lora_config.yaml
.venv-ft/bin/python -m mlx_lm lora --config finetune/lora_config_round2.yaml

# 4. Evaluación sobre los 30 objetivos de prueba y análisis
#    (con los servidores de scripts/demo.sh arriba)
scripts/eval_d2.sh
```

El paso 3 deja los puntos de control en `finetune/adapters/`; el elegido por
validación se copia a `finetune/adapters/final/`, que es el que usan la app y la
evaluación. Las alternativas descartadas se reproducen con
`finetune/lora_answer_only.yaml` y `finetune/lora_candidates_only.yaml`
(datos: `make_data.py --format answer` y `--format candidates`).

## Estructura

| Ruta | Qué es |
|---|---|
| `LoLdle_Classic.ipynb` | Motor del juego: roster, feedback, checker de restricciones, parser, loop y métricas. Fuente única de la lógica. |
| `run_benchmark.py` | Arnés de evaluación. Ejecuta las celdas del notebook y juega N partidas contra un servidor compatible con OpenAI; `--submit` elige qué parte de la respuesta recibe el juego. |
| `pipeline_app/` | App del pipeline en vivo (`server.py` + `index.html`), sólo biblioteca estándar. |
| `scripts/demo.sh` | Levanta los dos servidores de modelo y la app: lo que muestra el video. |
| `scripts/eval_d2.sh` | Reproduce los números de prueba del Entregable 2. |
| `finetune/README.md` | Cómo se hizo el fine-tuning, paso a paso, y cómo usar el modelo ajustado. |
| `finetune/make_data.py` | Genera los datos de entrenamiento con el motor del notebook. |
| `finetune/lora_*.yaml` | Configuraciones de entrenamiento, comentadas con lo medido. |
| `finetune/adapters/final/` | El adaptador LoRA elegido del Entregable 2 (45 MB). |
| `finetune/logs/` | Logs de las corridas de entrenamiento (D2 y D3). |
| `agents_d3/` | Sistema de agentes del Entregable 3: controlador (`runtime.py`), estado y herramientas (`state.py`), cliente del modelo, evaluación (`evaluate.py`, `select.py`, `analyze.py`) y app de la demo (`app.py` + `index.html`). README propio. |
| `agents_d3/prompts/` | Un prompt versionado por agente (`memory.txt`, `selector_paginas.txt`, `verifier.txt`), sus ejemplos y los textos de ablación. |
| `docs/d3/` | `ARQUITECTURA.md` (grafo, contrato de cada agente, técnicas), diagrama (`pipeline.pdf`/`.png`) y `videoD3.mp4`. |
| `results/d3/` | Entregable 3: `raw/` (trazas de la prueba final, con los mensajes entre agentes), `dev/` (validación), `selection.json` (pesos y hashes congelados), `summary.json`/`.csv`, `ANALISIS_D3.md`. `v1/`, `v2_herramientas/` y `v3/` son protocolos anteriores; `probes*` son exploraciones, no resultados. |
| `scripts/demo_d3.sh` | Levanta el servidor MLX y la app del Entregable 3 (puerto 8766): lo que muestra su video. |
| `scripts/eval_d3.sh` | `test`: protocolo congelado de 30 objetivos del Entregable 3 (`valid`: ver `agents_d3/README.md`). |
| `finetune/make_data_d3.py`, `finetune/lora_config_d3*.yaml` | Datos y rondas del adaptador del Entregable 3; `finetune/adapters/d3_paginas_cot3/` es el seleccionado (45 MB). |
| `analyze_d2.py` | Métricas, comparación pareada, estrategias evaluadas y casos de falla. |
| `docs/make_pipeline_diagram.py` | Diagrama del pipeline para el PDF (`docs/pipeline_diagram*.pdf`). |
| `results/d2/` | Resultados del Entregable 2: `ANALISIS_D2.md`, `summary.json`, trazas por variante en `raw/`, evaluaciones de validación en `dev/`, partidas jugadas en la app en `app_runs/`. |
| `results/` | Resultados del Entregable 1 (`ANALISIS.md`, `informe.html`, trazas en `raw/`). |
| `analyze_results.py`, `baselines.py` | Análisis y líneas base del Entregable 1. |
| `Evidencia.md` | Evidencia del Entregable 1: una partida con `ministral-3-8b-instruct-2512`, exportada de LM Studio. |

## Entregable 1

El diagnóstico de partida está en **[results/ANALISIS.md](results/ANALISIS.md)**
(versión navegable: [results/informe.html](results/informe.html)): 10 modelos
open-weight de hasta 8B, 30 partidas cada uno, contra líneas base sin LLM. La
deducción perfecta resuelve el 100% sin violar nada; ocho de los diez modelos quedan
en la banda del azar y sólo los dos Ministral la superan de forma significativa.

```bash
python3 run_benchmark.py      # 10 modelos × 30 partidas vía LM Studio -> results/raw/
python3 baselines.py          # líneas base sin LLM                     -> results/baselines.json
python3 analyze_results.py    # métricas e informe                      -> results/ANALISIS.md
```

Configuración: 30 partidas, 10 intentos, `SEED=777`, `temperature=0`,
`max_tokens=64`, prompt en rol `system`; `qwen3.5-4b` necesita
`reasoning_effort: "none"` (declarado en `MODEL_EXTRA_BODY`).
