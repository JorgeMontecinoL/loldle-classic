# Revisión de etiquetas del dataset del Selector (D4)

Las etiquetas no las produce un modelo de lenguaje: salen de aplicar las reglas del juego
(`agents_d3.state.violations`) al estado público reconstruido desde el feedback del motor.
Aun así se revisan de tres maneras.

## 1. Re-verificación automática completa

`python -m agents_d4.review_data` vuelve a calcular cada veredicto con una segunda
implementación de las reglas, escrita aparte y leyendo la página tal como la ve el
Selector (`verificacion_automatica.json`):

- Ronda 1: 2.503 ejemplos, 61.885 filas re-verificadas, **0 discrepancias**.
- Ronda 2 (`--data finetune/data/d4_selector_r2 --tag _r2`): 1.340 ejemplos, 33.144 filas, **0 discrepancias**.
- En cada ejemplo, el secreto de la partida, si está en la página y no fue excluido, queda «ok».
- `candidates` coincide siempre con las filas «ok».

## 2. Revisión asistida (Claude, no humana)

Claude revisó a mano, fila por fila, los dos primeros ejemplos de `muestra.md`
(50 filas): ejemplo 2394 (amarillo `regions [["Runeterra","Shurima"]]`, Amumu
`Shurima` ok por subconjunto; Blitzcrank y Braum x regions; Alistar excluido aunque
cumple) y ejemplo 1183 (dos amarillos; Nidalee ok, Lux x regions por el verde de
Ixtal, Neeko excluida). 50/50 veredictos correctos. Esta revisión no reemplaza la del
equipo.

## 3. Revisión humana del equipo

`muestra.md`: 40 ejemplos estratificados (20 con amarillo difícil, 8 con amarillo,
6 con candidatos, 6 sin candidatos; semilla 4242).

**Muestra declarada para la revisión humana.** Como las etiquetas salen de reglas y la
re-verificación automática (sección 1) cubre todas las filas, a mano se revisa una
submuestra fijada de antemano: los primeros ejemplos de cada tipo en el orden de
`muestra.md`, en la proporción de la muestra (5 amarillo difícil, 2 amarillo,
2 con candidatos, 1 sin candidatos): ejemplos 2394, 1183, 364, 66, 1699, 2078, 605,
530, 719 y 237. En ellos se revisan las filas «ok» y las «x» por campo amarillo:
**20 filas** (el ejemplo 237, sin candidatos, no tiene ninguna de esas filas). Para cada
una, la persona compara el valor de la fila con las pistas del estado y responde si la
etiqueta es correcta (✔) o no (✘, con el motivo). La revisión se hizo con una página
que muestra una fila por vez y guarda las marcas de cada revisor; su resumen se copia
en la tabla de abajo.

| Revisor | Fecha | Ejemplos | Filas revisadas | Errores |
|---|---|---:|---:|---:|
| Matías Caamaño | 2026-11-28 | 10 | 20 | 0 |

Resultado: las 20 etiquetas de la muestra declarada (8 «ok» y 12 «x» por campo amarillo, en 9 de los
10 ejemplos; el 237 no tiene filas de ese tipo) se marcaron correctas; **0 errores**. Las marcas, fila por
fila, están en `revision_humana.json`. Antes de marcar, Claude explicó cómo leer las pistas (verde, amarillo,
gris, año, ya jugados) y resolvió como ejemplo tres filas del ejemplo 2394 (Amumu, Blitzcrank y Braum);
las otras 17 las juzgó el revisor.
