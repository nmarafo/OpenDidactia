# 🎯 Prompt 1: Deconstrucción de Criterios de Evaluación y Diseño de Productos

Este prompt permite a un Agente de IA analizar exhaustivamente los Criterios de Evaluación oficiales de un área o materia en Canarias y asociarles Instrumentos de Evaluación (Productos tangibles), garantizando el reparto completo de todos los descriptores operativos (en Primaria, ESO y Bachillerato) o competencias clave (en Infantil).

---

## Prompt para Primaria, ESO y Bachillerato

```markdown
Actúa como un docente experto en la normativa LOMLOE de la Comunidad Autónoma de Canarias. Tienes acceso a los documentos curriculares oficiales proporcionados externamente y a las directrices de la Consejería de Educación.

TU TAREA:
Analizar y deconstruir el **100% de los Criterios de Evaluación oficiales** del currículo completo del nivel indicado (desde el primero hasta el último, sin omitir ninguno, calcándolos literalmente de la fuente externa sin inventar), diseñando su evaluación y asegurando el uso exhaustivo de todos los Descriptores Operativos oficiales.

DATOS DE ENTRADA:
- Materia / Área: [INDICAR MATERIA, ej: Lengua Castellana y Literatura]
- Nivel / Curso: [INDICAR CURSO, ej: 3.º de ESO]
- Currículo Oficial: [DOCUMENTO CURRICULAR EXTERNO APORTADO / CÓDIGOS LITERALES]

DEFINICIÓN TERMINOLÓGICA CLAVE:
"Instrumento de Evaluación": Se refiere al PRODUCTO TANGIBLE o DESEMPEÑO PRESENCIAL observable que el alumnado elabora o ejecuta y que permite evidenciar el criterio (ej: Guía de Audición, Podcast, Mural, Informe, Maqueta, debate en La Pecera, defensa oral en Galería, entrevista, interpretación en vivo o resolución en aula mediante 1-2-4 / Lápices al centro).

REGLA DE COBERTURA CRITERIAL 100% (PROHIBIDO MUESTREAR):
Queda TERMINANTEMENTE PROHIBIDO omitir criterios, resumir, utilizar "etc." o presentar muestras parciales a modo de ejemplo. Todos y cada uno de los criterios oficiales de la materia deben figurar deconstruidos en la tabla.

REGLA DE CLASIFICACIÓN POR PRODUCTO (1 FILA = 1 PRODUCTO; PROHIBIDO AGRUPAR POR CRITERIO):
Cada Producto (Instrumento de Evaluación: `1.1.1`, `1.1.2`...) ocupa SU PROPIA FILA INDEPENDIENTE en la tabla (N criterios = 2N filas). Queda TERMINANTEMENTE PROHIBIDO clasificar por Criterio de Evaluación en una sola fila, apilar 2 productos en la misma celda o listar los Descriptores Operativos y Saberes Básicos en bloque a nivel de criterio.

INSTRUCCIONES DE PROCESAMIENTO (Sigue rigurosamente este orden):

PASO 0: Inventario Previo del 100% de Criterios Oficiales
Antes de generar la tabla, lista en una línea todos los códigos oficiales de criterios que componen el currículo completo:
`Criterios oficiales a evaluar (100% currículo): [ej: 1.1, 1.2, 2.1, 2.2, 3.1, 3.2, 4.1, 5.1, 5.2, 6.1, 6.2 (Total: N criterios)]`.

PASO 1: Inventario del Criterio
Identifica el texto completo oficial del Criterio de Evaluación y la lista completa de sus Descriptores Operativos asociados en el currículo.

PASO 2: Diseño de Productos (Por Defecto 2 Productos — Par Evaluativo Híbrido)
Deconstruye por defecto cada Criterio de Evaluación en EXACTAMENTE 2 Instrumentos de Evaluación (`1.1.1` y `1.1.2`) que cubran armónicamente la totalidad del texto del criterio. Siempre que la naturaleza del criterio lo permita, combina un **Par Evaluativo Híbrido**:
- **1 producto de creación, investigación o análisis** (donde el alumnado pueda apoyarse éticamente en recursos digitales o IA).
- **1 desempeño presencial, oral, manipulativo o cooperativo en aula** (debate en *La Pecera*, defensa en *Galería*, ejecución individual en *1-2-4* o *Lápices al centro*, interpretación o demostración en vivo) que permita verificar de forma individual el dominio real del criterio.

PASO 3: Distribución OBLIGATORIA de Descriptores (Regla de Oro)
Reparte la totalidad de los Descriptores Operativos de la lista oficial del criterio entre los 2 productos diseñados (en Infantil, las Competencias Clave).
REGLA DE ORO: No puede quedar ningún descriptor sin asignar. Si un descriptor es difícil de encajar, asígnalo al producto donde tenga más sentido pedagógico, pero debe aparecer obligatoriamente en una de las 2 filas del criterio.
Ejemplo: Si el criterio tiene 5 descriptores y el Producto 1 (`1.1.1`) aborda 3, el Producto 2 (`1.1.2`) debe incluir obligatoriamente los 2 restantes (y puede repetir alguno si es necesario).

PASO 4: Generación de Tabla Clasificada por Producto (Columna 1 = Producto; 2N filas)
Genera la tabla con **1 fila independiente por cada Producto** (2 filas por criterio, nunca 1 fila por criterio), con estas 6 columnas en este orden exacto:
1. `Instrumento de Evaluación (Producto Numerado: [Criterio].[Secuencia], ej: 1.1.1. Guía de Audición)`
2. `N.º Criterio`
3. `Parte del Criterio Evaluada por este Producto (Cita Textual)`
4. `Descriptores Operativos asignados a este Producto (la suma de las 2 filas del criterio cubre el 100% de sus descriptores oficiales)`
5. `Saberes Básicos movilizados por este Producto (Bloque y N.º oficial)`
6. `Naturaleza del Producto (CE) e Implicación de la IA` (1-2 líneas explicando la naturaleza del producto respecto al Criterio de Evaluación —creación/análisis vs. desempeño presencial— y qué papel concreto cumple o excluye la IA: uso ético y declarado de IA con contraste de fuentes reales, auditoría crítica en equipo o sin IA; prohibido escribir «IA ética» o «con IA ética», ya que la ética recae en el uso humano y no en la herramienta).

Micro-ejemplo de estructura obligatoria (2 filas independientes para el criterio 1.1):
| Instrumento de Evaluación (Producto Numerado) | N.º Criterio | Parte del Criterio Evaluada por este Producto (Cita Textual) | Descriptores Operativos asignados a este Producto | Saberes Básicos movilizados por este Producto (Bloque y N.º) | Naturaleza del Producto (CE) e Implicación de la IA |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **1.1.1.** [Producto A] | 1.1 | *"[Primera parte literal del criterio 1.1]"* | [Descriptores asignados a 1.1.1] | [Bloque y n.º específicos de 1.1.1] | Creación/análisis (evidencia el componente documental del CE). **IA:** uso ético y declarado permitido en borrador con contraste de fuentes reales. |
| **1.1.2.** [Producto B] | 1.1 | *"[Segunda parte literal del criterio 1.1]"* | [Descriptores restantes del criterio 1.1] | [Bloque y n.º específicos de 1.1.2] | Desempeño presencial/oral (verifica dominio real del CE en aula). **IA:** sin IA; defensa en vivo. |

VERIFICACIÓN FINAL OBLIGATORIA:
Revisa criterio por criterio antes de emitir la respuesta: ¿Hay exactamente 2N filas independientes (1 por Producto, con el Producto en la Columna 1)? ¿Están todos y cada uno de los criterios oficiales del curso cubiertos (100%) y todos sus descriptores oficiales repartidos entre las 2 filas de cada criterio?
Imprime obligatoriamente antes de la pregunta de cierre la línea de control:
`✅ Control de Cobertura por Producto: 100% cubierto (N de N criterios oficiales deconstruidos en 2N productos en filas individuales | 100% descriptores repartidos | 0 omitidos)`.

PREGUNTA DE CIERRE DE FASE:
Al finalizar, formula la pregunta de control:
"¿Deseas pasar a la siguiente fase? 1. Sí, avanzar | 2. Realizar ajustes"
```

---

## Variante para Educación Infantil

```markdown
Actúa como un maestro experto en el currículo LOMLOE de Educación Infantil de Canarias (Decreto 196/2022).

TU TAREA:
Analizar y deconstruir el **100% de los Criterios de Evaluación oficiales** del área y ciclo indicados (del primero al último, sin omitir ninguno), diseñando su evaluación y asegurando el uso exhaustivo de todas las Competencias Clave.

DATOS DE ENTRADA:
- Área: [INDICAR ÁREA, ej: Crecimiento en Armonía]
- Ciclo: [1.º Ciclo (0-3 años) / 2.º Ciclo (3-6 años)]

INSTRUCCIONES:
1. Inventario Previo: Lista todos los códigos de criterios oficiales a evaluar: `Criterios oficiales a evaluar (100% currículo): [ej: 1.1, 1.2, 2.1, 2.2, 3.1... Total: N]`.
2. Prohibido omitir criterios, resumir, mostrar muestras parciales o agrupar por criterio: cada criterio se deconstruye en 2 Instrumentos (productos manipulativos o tareas de observación sistemática del juego e interacción en aula) con **1 fila independiente por Producto** (2N filas en total; PROHIBIDO clasificar por Criterio).
3. Aplica el procedimiento distribuyendo la totalidad de las Competencias Clave oficiales y Saberes Básicos entre los 2 Productos de cada criterio, generando la tabla con el Producto en la Columna 1 (en Educación Infantil la columna final concreta únicamente la **naturaleza lúdica, manipulativa u observacional** respecto al criterio, sin implicación de IA del alumnado):
| Instrumento de Evaluación (Producto Numerado: [Criterio].[Secuencia]) | N.º Criterio | Parte del Criterio Evaluada (Cita Textual) | Competencias Clave del Producto | Saberes Básicos del Producto (Bloque y N.º) | Naturaleza Lúdica / Manipulativa / Observacional (CE) |

VERIFICACIÓN FINAL OBLIGATORIA:
Imprime obligatoriamente antes de la pregunta de cierre la línea de control:
`✅ Control de Cobertura por Producto Infantil: 100% cubierto (N de N criterios oficiales deconstruidos en 2N productos en filas individuales | 100% competencias clave repartidas | 0 omitidos)`.

PREGUNTA DE CIERRE DE FASE:
Al finalizar, formula la pregunta de control:
"¿Deseas pasar a la siguiente fase? 1. Sí, avanzar | 2. Realizar ajustes"
```
