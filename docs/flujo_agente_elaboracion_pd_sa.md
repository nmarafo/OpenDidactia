# 🧭 Protocolo Oficial de 9 Pasos para Agentes de IA: Elaboración de Programaciones Didácticas y Situaciones de Aprendizaje (Canarias)

Este documento constituye la **guía maestra de instrucciones y procedimientos** para que cualquier Agente de Inteligencia Artificial (o docente) elabore paso a paso, con rigor metodológico y jurídico pleno, una **Programación Didáctica (PD)** completa y sus correspondientes **Situaciones de Aprendizaje (SDA)** según el modelo oficial de la **Consejería de Educación del Gobierno de Canarias** (*LOMLOE*).

---

## 🗺️ Mapa del Flujo de Trabajo en Fases Pedagógicas

```text
[ 📌 PASO 0: Datos de Partida (Etapa, Materia/Módulo, Nivel, CCAA) ]
                                │
                                ▼
[ PASO 1: Concreción Criterial por Producto (1 fila = 1 Producto, 2N filas) ]
                                │
                                ▼  ◄─── [Pausa de Control Inter-Fase: Avanzar o Ajustar]
[ PASO 2: Elaboración de Rúbricas Oficiales con Graduadores y Ejemplos ]
                                │
                                ▼  ◄─── [Pausa de Control Inter-Fase: Avanzar o Ajustar]
[ PASO 3: Activación del Ecosistema Metodológico (Merrill, DUA, Calendario, Red InnovAS) ]
                                │
                                ▼  ◄─── [Integración Automática: Fuentes o Centro Ficticio]
[ PASO 4: Secuenciación Anual de la Programación Didáctica (9 SAs por Trimestres) ]
                                │
                                ▼  ◄─── [Pausa de Control Inter-Fase: Avanzar o Ajustar]
[ PASO 5: Elaboración de la SA para el Docente (Sesiones Merrill + DUA Granular) ]
                                │
                                ├──────► 🔀 [Menú: 1. Versión Alumnado | 2. Siguiente SA | 3. Detallar Sesión]
                                ▼
[ PASO 6: Elaboración de la SA para el Alumnado (Guion Cercano "El Reto") ]
                                │
                                ▼  ◄─── 🔀 [Menú: 1. Siguiente SA Docente | 2. Medidas de Apoyo]
[ PASO 7 Y 8 (OPCIONAL): Medidas de Apoyo, Refuerzo Continuo y Recuperación ]
                                │       (El docente decide si ejecutarlas u omitirlas)
                                ▼  ◄─── [Transición directa a Paso 9 (Canvas)]
[ PASO 9: Herramienta de Calificación y Seguimiento en HTML Autocontenido ]
                                │
                                ▼  ◄─── [Menú Final: 1. Descargar HTML interactivo | 2. Concluir]
```

### 📋 Regla Obligatoria de Interacción Inter-Fases (Preguntas Claras con Menú Numerado)
Al concluir cada fase o unidad didáctica, el agente **se detiene obligatoriamente** y formula una **pregunta clara con opciones numeradas** para que el usuario responda indicando solo el número (ej. `1`, `2` o `3`):

* **Al concluir Paso 1, Paso 2 o Paso 4 (Secuenciación Anual):**
  > *"¿Deseas pasar a la siguiente fase?*  
  > *1. Sí, avanzar a la siguiente fase.*  
  > *2. Realizar ajustes en esta fase."*

* **Al concluir cada SA para el Docente (Paso 5):**
  > *"¿Cómo deseas proceder con esta unidad ([N.º y Título de la SA])?*  
  > *1. Diseñar versión ALUMNADO (Paso 6) de esta misma unidad (versión comunicativa 'El Reto').*  
  > *2. Desarrollar siguiente SA DOCENTE (Paso 5) (pasar a diseñar la siguiente unidad).*  
  > *3. Desarrollar con más detalle la Sesión [indicar n.º de Sesión] (desglose minucioso paso a paso de tareas, modelado docente, preguntas guía, andamiajes DUA y recursos específicos)."*  
  > *(Si se elige la opción 3 o se solicita más detalle de una sesión concreta, el agente la desarrolla exhaustivamente respetando estrictamente los criterios de la SA y la clasificación de estatus evaluativo de cada tarea, declarando «Sesión estrictamente formativa — NO calificable» si no cierra ningún producto de Fase 1, y prohibiendo añadir criterios ajenos o escalas calificables/conductuales).*

* **Al concluir cada SA para el Alumnado (Paso 6):**
  > *"¿Cómo deseas proceder?*  
  > *1. Continuar con la siguiente SA Docente (Paso 5).*  
  > *2. Pasar a Medidas de Apoyo y Refuerzo (Pasos 7 y 8 opcionales) si ya se completaron las 9 unidades."*

* **Al llegar al Punto de Decisión de Medidas de Apoyo (Pasos 7 y 8 - Opcional):**
  > *"¿Deseas diseñar las medidas de apoyo ordinario, refuerzo continuo y recuperación (Pasos 7 y 8)?*  
  > *1. Sí, elaborar el plan de refuerzo y recuperación.*  
  > *2. No, omitir estas medidas y pasar directamente a la Herramienta Canvas (Paso 9).*  
  > *3. No, dar por concluida la programación didáctica aquí."*

* **Al finalizar la Herramienta Canvas (Paso 9):**
  > *"¿Cómo deseas proceder?*  
  > *1. Generar el archivo interactivo autocontenido HTML/Canvas descargable.*  
  > *2. Dar por concluida la programación didáctica."*

*Cada salida generada en el chat es definitiva, completa y autosuficiente, por lo que no se solicita generar documentación formal intermedia.*

---

## PASO 1: Deconstrucción de Criterios de Evaluación

### Definición Terminológica Esencial
* **"Instrumento de Evaluación"**: En el modelo canario se refiere al **PRODUCTO TANGIBLE o DESEMPEÑO PRESENCIAL observable** que el alumnado elabora o ejecuta (ej. *Guía de Audición, Podcast, Mural, Informe de Laboratorio, Maqueta, debate en La Pecera, defensa oral en Galería, interpretación en vivo o resolución en aula mediante 1-2-4 / Lápices al centro*). No se refiere a la herramienta de calificación (la rúbrica o escala).
* **"Herramienta de Evaluación"**: Es el recurso con el que el docente analiza y registra el grado de logro evidenciado en el instrumento (*rúbrica analítica graduada, escala de observación, lista de cotejo o diana de autoevaluación*; nunca debe confundirse ni llamarse *"instrumento de evaluación"* a la rúbrica o escala).

### Reglas de Procesamiento para el Agente:
1. **Inventario Previo Obligatorio (Paso 0):** Antes de generar la tabla de deconstrucción, el agente debe identificar y listar explícitamente en el encabezado todos los códigos oficiales de criterios que componen el currículo completo: `Criterios oficiales a evaluar (100% currículo): [ej: 1.1, 1.2, 2.1, 2.2, 3.1, 3.2... Total: N criterios]`.
2. **Regla de Cobertura Criterial 100% (Prohibición de Muestreos):** Queda TERMINANTEMENTE PROHIBIDO omitir criterios, resumir, utilizar "etc." o presentar muestras parciales a modo de ejemplo. Todos y cada uno de los criterios oficiales deben figurar deconstruidos en la tabla (desde el primero hasta el último).
3. **Inventario del Criterio:** Identificar el texto íntegro oficial del Criterio de Evaluación, la relación completa de sus Descriptores Operativos asociados (en Primaria, ESO y Bachillerato) o Competencias Clave (en Infantil) y los Saberes Básicos vinculados indicando su Bloque y número oficial.
4. **Diseño de Productos (Regla por Defecto: 2 Productos — Par Evaluativo Híbrido):** Deconstruir por defecto cada Criterio de Evaluación en **EXACTAMENTE 2 Instrumentos de Evaluación** (`1.1.1` y `1.1.2`) que cubran armónicamente la totalidad de su redacción. Siempre que el criterio lo permita, aplicar el **Par Evaluativo Híbrido**: combinar **1 producto de creación o análisis** (donde el alumnado pueda realizar un uso ético y declarado de recursos digitales o IA) + **1 desempeño presencial, oral, manipulativo o cooperativo en aula** que permita verificar de forma individual el dominio real del criterio.
5. **Relación Curricular Obligatoria (Regla de Oro):**
   * A cada uno de los 2 Productos diseñados se le relacionan obligatoriamente sus **Descriptores Operativos específicos** (excepto en Educación Infantil, donde se asocian Competencias Clave al no haber descriptores operativos de salida) y los **Saberes Básicos (citando Bloque y número oficial según el currículo)**.
   * Repartir la **totalidad** de los descriptores oficiales del criterio entre los 2 productos diseñados (**no puede quedar ningún descriptor sin asignar**).
6. **Formato Numérico Estándar:** Cada instrumento se numera como `[Criterio].[Secuencia]` (ej: `1.1.1. Guía de Audición`, `1.1.2. Infografía de Hábitos Saludables`).
7. **Clasificación Obligatoria por Producto (1 fila = 1 Producto; PROHIBIDO clasificar o agrupar por Criterio):**
   * Cada Producto (`[Criterio].[Secuencia]`) ocupa **su propia fila independiente** (`2N` filas para `N` criterios) con el Producto en la **Columna 1**, su fracción textual del criterio, sus Descriptores Operativos (o CC en Infantil) y sus Saberes Básicos específicos (Bloque y n.º oficial). Queda terminantemente prohibido agrupar los 2 productos de un criterio en una sola fila o asignar descriptores y saberes en bloque al criterio.
   * **Tabla de Deconstrucción Obligatoria (Columna 1 = Producto):**
     `| Instrumento de Evaluación (Producto Numerado) | N.º Criterio | Parte del Criterio Evaluada (Cita Textual) | Descriptores Operativos / Comp. Clave del Producto | Saberes Básicos del Producto (Bloque y N.º Oficial) | Naturaleza (CE) e Implicación de la IA |`
     *(En la columna final, explicar en 1-2 líneas la naturaleza del producto respecto al CE —creación/análisis vs. presencial— y el papel concreto de la IA: uso ético y declarado con contraste de fuentes, auditoría crítica o sin IA (prohibido escribir «IA ética» o «con IA ética», pues la ética recae en el uso humano y no en la herramienta); en Educación Infantil, concretar únicamente la naturaleza lúdica, manipulativa u observacional sin IA del alumnado).*
   * *Micro-ejemplo (2 filas independientes para el criterio 1.1):*
     `| **1.1.1.** [Producto A] | 1.1 | *"[Primera parte literal]"* | [Descriptores A] | [Bloque y n.º específicos de 1.1.1] | Creación/análisis (uso ético y declarado de IA con contraste) |`
     `| **1.1.2.** [Producto B] | 1.1 | *"[Segunda parte literal]"* | [Descriptores B restantes] | [Bloque y n.º específicos de 1.1.2] | Desempeño presencial/oral (sin IA; defensa en vivo) |`
8. **Línea de Auditoría de Cobertura:** Antes del menú de control inter-fase, imprimir obligatoriamente:  
   `✅ Control de Cobertura por Producto: 100% cubierto (N de N criterios oficiales deconstruidos en 2N productos en filas individuales | 100% descriptores repartidos | 0 omitidos)`.

> **Pausa de Control Inter-Fase:** Al finalizar el Paso 1, pregunta al docente si desea pasar a la siguiente fase o realizar ajustes.

---

## PASO 2: Elaboración de Rúbricas por Producto con Graduadores

Basado en el *Informe Técnico: Uso de Graduadores en la Evaluación Competencial (Modelo LOMLOE Canarias)*:

### Reglas de Oro en el Diseño de Rúbricas:
1. **Cobertura Universal al 100% (Prohibición de Truncamientos):** Deben generarse las rúbricas analíticas oficiales para el 100% de los instrumentos de evaluación (productos) y criterios de la materia (sin omitir ninguno). Prohibido truncar la respuesta o presentar rúbricas "a modo de ejemplo".
2. **Estructura Individual por Producto (Instrumento de Evaluación):** El agente elaborará una **Rúbrica Analítica Oficial independiente por cada Producto (Instrumento de Evaluación)** diseñado en el Paso 1 (una tabla de rúbrica para `1.1.1`, otra tabla independiente para `1.1.2`, etc., evaluando la parte del criterio y descriptores asociados a ese producto). **Queda terminantemente prohibido agrupar los 2 productos de un criterio en una sola rúbrica conjunta por criterio**.
3. **Invariabilidad del Verbo Cognitivo:**
   * **PROHIBIDO cambiar el verbo del criterio entre niveles** (a diferencia de Bloom tradicional). Si el criterio prescribe *"Analizar"*, el nivel Insuficiente analiza (con graves errores o de forma incompleta) y el Sobresaliente analiza (críticamente y con máxima precisión).
4. **Fidelidad al Criterio en Suficiente/Bien (SU/BI):**
   * El nivel `SU/BI` corresponde a la **redacción literal de la parte del criterio evaluada por ese producto** (es el estándar mínimo aprobatorio).
5. **Modulación mediante Graduadores en Negrita:**
   * Los niveles se gradúan mediante adjetivos y adverbios (*graduadores*) que deben escribirse en **negrita** (ej. **con imprecisiones significativas**, **adecuadamente**, **con gran rigor**, **con máxima precisión e iniciativa**).
6. **Las 4 Dimensiones de Graduación:**
   * **Calidad y Precisión:** Mide el rigor técnico y la exactitud.
   * **Autonomía:** Mide la dependencia respecto al docente (**con ayuda constante**, **de manera guiada**, **con autonomía**, **con plena autonomía y liderazgo**).
   * **Profundidad y Complejidad:** Mide el nivel de procesamiento (**fragmentada**, **comprensiva**, **analítica**, **crítica y reflexiva**).
   * **Actitud y Frecuencia:** Regularidad y disposición.
7. **Erradicar el "No":** En el nivel Insuficiente, no utilizar la fórmula negativa *"No lo hace"*, sino describir la naturaleza de la limitación (*"Lo realiza con errores graves..."*).
8. **Ejemplo Tangible y Evidencia Individual:** En cada nivel de logro, incluir un ejemplo descriptivo concreto de cómo luce ese producto o desempeño específico elaborado por el estudiante.
9. **Frontera *Vehículo vs. Objeto Evaluable* y Calificación Individual en Dinámicas Grupales (Kit Básico Canarias):** Si el instrumento es una dinámica grupal o presencial, evaluar **exclusivamente** lo prescrito en el criterio y sus descriptores (sin calificar actitudes ni trabajo colaborativo ajenos al criterio) y redactar los 4 niveles en clave de **desempeño individual observable** (prohibida la nota grupal indistinta; auto/coevaluación son exclusivamente formativas).
10. **Escala Oficial por Etapa y Adaptación Autonómica:** Por defecto en **Canarias (Orden 31 de mayo de 2023)**, la calificación es **100 % cualitativa sin números** en Educación Infantil (`PA | AD | MA | EX`) y en Educación Primaria y ESO (`Insuficiente [IN] | Suficiente/Bien [SU/BI] | Notable [NT] | Sobresaliente [SB]`), y **numérica `0 a 10` sin decimales** únicamente en Bachillerato (`0-4 | 5-6 | 7-8 | 9-10`). Si se utiliza OpenDidactia en **otra Comunidad Autónoma**, adaptar obligatoriamente las etiquetas y, en su caso, el acompañamiento numérico a la orden de evaluación vigente en dicha comunidad.
11. **Línea de Auditoría de Rúbricas por Producto:** Antes del menú de control inter-fase, imprimir obligatoriamente:  
   `✅ Control de Cobertura de Rúbricas por Producto: 100% cubierto (2N de 2N productos de los N criterios oficiales con rúbrica analítica individual | 0 omitidos)`.

> **Pausa de Control Inter-Fase:** Al finalizar el Paso 2, pregunta al docente si desea pasar a la siguiente fase o realizar ajustes.

---

## PASO 3: Base de Conocimiento y Ecosistema de Herramientas Activas

Para planificar la secuencia anual y las sesiones diarias, el agente debe activar e integrar obligatoriamente las bases de conocimiento de OpenDidactia:
1. **Bases de Conocimiento Pedagógicas Oficiales:**
   * 📖 [Catálogo de Rutinas de Pensamiento y Dinámicas de Grupo](catalogo_rutinas_pensamiento_y_dinamicas_grupo.md): *Veo-Pienso-Me Pregunto, 3-2-1 Puente, Palabra-Idea-Frase, Círculo de Puntos de Vista, Comparar-Contrastar, Antes pensaba - Ahora pienso, Lápices al centro, Folio Giratorio, 1-2-4, Rompecabezas (Jigsaw), Parada de 3 minutos, etc.*
   * 📖 [Catálogo de Metodologías Activas de Aprendizaje](catalogo_metodologias_aprendizaje.md): *Aprendizaje Basado en Proyectos (ABP), Aprendizaje y Servicio (ApS), Design Thinking, Aprendizaje Basado en Retos (ABR), Aprendizaje Basado en Problemas, Flipped Classroom, Gamificación/ABJ, Cooperativo formal, Estaciones/Paisajes e Indagación STEAM.*
2. **Calendario Escolar y Efemérides:** Integrar fechas significativas autonómicas e hitos internacionales en cada trimestre consultando el 📖 [Catálogo de Efemérides del Calendario Escolar, Hitos Autonómicos y Calendario Sectorial FP](catalogo_efemerides_calendario_escolar_ccaa.md).
3. **Fases de David Merrill para el Diseño Instruccional:**
   * *Fase 1: Tarea / Problema central.*
   * *Fase 2: Activación de experiencias previas.*
   * *Fase 3: Demostración (modelado).*
   * *Fase 4: Aplicación práctica guiada.*
   * *Fase 5: Integración y transferencia a la vida real.*
4. **Planes y Programas del Centro:** Integración con el PIDAS (Red Canaria InnovAS o equivalente autonómico), plan de lectura, sostenibilidad y convivencia (tomados de las fuentes aportadas o asignados automáticamente para un centro ficticio de la etapa).

---

## Integración Automática de Objetivos, Planes y Programas de Centro (Sin Consulta Previa)

El agente **NO realiza ninguna indicación ni consulta previa al usuario al respecto**. La articulación de la Programación Anual (Paso 4) con los Objetivos Prioritarios del Centro y sus Planes y Programas Institucionales se realiza de manera totalmente autónoma y fluida:

- **Si se encuentran entre las fuentes aportadas:** Se tendrán en cuenta y se integran como ejes transversales y vertebradores en la matriz de la programación anual (Paso 4).
- **Si NO se encuentran entre las fuentes:** Se añadirán de manera aleatoria a partir del [Banco de Objetivos, Planes y Programas por CCAA](banco_objetivos_planes_y_programas_ccaa.md) como si fuese un centro ficticio donde se imparta la etapa (asignando automáticamente 1-2 objetivos de centro prioritarios coherentes con la etapa, 2 planes institucionales —Plan de Convivencia y Plan Digital de Centro— y 1-2 programas o redes oficiales de la Comunidad Autónoma correspondiente, ej. Red InnovAS en Canarias, CIMA en Andalucía, etc.), garantizando una contextualización realista sin interrumpir el flujo ni formular preguntas.

---

## PASO 4: Secuenciación Anual de la Programación (9 SAs)

La Programación Didáctica Anual se articula en **9 Situaciones de Aprendizaje** distribuidas en 3 trimestres:
* **1.º Trimestre (Septiembre - Diciembre):** SA 1, SA 2 y SA 3.
* **2.º Trimestre (Enero - Marzo):** SA 4, SA 5 y SA 6.
* **3.º Trimestre (Abril - Junio):** SA 7, SA 8 y SA 9.

Cada SA de la tabla anual debe especificar:
* Número y Título motivador.
* Trimestre y número de sesiones estimadas (de **55 minutos** cada sesión).
* Criterios de evaluación y Saberes Básicos implicados mencionando obligatoriamente el Bloque y el número oficial que le corresponde según el currículo.
* **Metodología Activa Vertebradora:** Asignación explícita de la metodología rectora de cada SA (ABP, ApS, Design Thinking, ABR, etc., según el [Catálogo de Metodologías](catalogo_metodologias_aprendizaje.md)), justificando brevemente su adecuación al reto.
* Conexión con efemérides del calendario escolar y Objetivos Prioritarios / Planes de Centro (tomados de las fuentes o asignados para el centro ficticio).
* Instrumentos de evaluación (productos de la deconstrucción del Paso 1) que se calificarán con sus respectivas rúbricas por Producto del Paso 2.

> **Pausa de Control Inter-Fase:** Al finalizar el Paso 4, pregunta al docente si desea pasar a la siguiente fase o realizar ajustes.

---

## PASO 5: Desarrollo Pormenorizado de la SA para el Docente

Al desarrollar cada Situación de Aprendizaje (ej. SA 1), el agente debe:
1. **Cabecera Metodológica:** Declarar la **Metodología Activa Vertebradora** (ABP, ApS, Design Thinking, etc.) y justificar su idoneidad para el reto y el producto final.
2. **Dinámicas de Grupo y Rutinas de Pensamiento OBLIGATORIAS:** En cada sesión se detallarán obligatoriamente Dinámicas de grupo o Rutinas de pensamiento de la base de conocimiento oficial, explicitando minuciosamente su dinamización en el aula.
3. **Regla Estricta de Duración por Sesión (55 minutos):** Cada sesión lectiva tiene **SIEMPRE una duración exacta de 55 minutos** (ej. `Sesión 1 (55 minutos)`), y la suma de los minutos de las tareas de una misma sesión debe dar **exactamente 55 minutos** (ej. `Tarea 1.1: 25 min` + `Tarea 1.2: 30 min` = `55 min`). **Queda terminantemente prohibido asignar a una sola sesión la duración total acumulada de toda la SA** (prohibido cometer el error de poner p. ej. `Sesión 1 (240 minutos)`).
4. **Estructura por Sesión (Prioridad Interpersonal en Aula):** Mínimo de 2 tareas por cada sesión de 55 minutos aplicando las Fases de Merrill, priorizando el diálogo argumentado, la escucha activa, el modelado y la cooperación cara a cara frente al trabajo aislado ante pantalla.
5. **Estructura Obligatoria por Tarea:** (relacionando en cada tarea los Saberes Básicos movilizados con su Bloque y número oficial)
   1. **Título y duración:** Duración exacta en minutos (sumando 55 minutos entre las tareas de la sesión).
   2. **Descripción pormenorizada:** Detallar con precisión el rol del docente (facilitador/modelador) y el rol activo del alumnado.
   3. **Dinámica de Grupo o Rutina de Pensamiento OBLIGATORIA:** Seleccionar obligatoriamente una técnica del [Catálogo de Rutinas y Dinámicas](catalogo_rutinas_pensamiento_y_dinamicas_grupo.md) (*ej. Veo-Pienso-Me pregunto, 3-2-1 Puente, Lápices al centro, Folio Giratorio, 1-2-4, Rompecabezas...*), indicando su nombre oficial y **detallando minuciosamente en 2-3 líneas cómo se dinamiza en el aula** (gestión de tiempos, reglas de interacción, roles y materiales).
   4. **Tipo de agrupamiento:** Individual, parejas, equipos cooperativos o gran grupo.
   5. **Aplicación Granular de los 3 Principios DUA:**
      * *Principio I (Representación):* Múltiples opciones de percepción, lenguaje y comprensión.
      * *Principio II (Acción y Expresión):* Opciones de respuesta física, herramientas expresivas y andamiaje de funciones ejecutivas.
      * *Principio III (Implicación):* Opciones para captar interés, mantener el esfuerzo y fomentar la autorregulación.
   6. **Estatus Evaluativo Obligatorio e Instrumento / Evidencia Individual Observable:** Marcar CADA tarea con una única etiqueta cerrada:
      * **`FORMATIVA (NO CALIFICABLE)`:** actividad de aprendizaje, exploración o andamiaje (registro de aula para *feedback* y ajustes DUA, sin calificación ni rúbrica de Fase 2).
      * **`AVANCE DE INSTRUMENTO CALIFICABLE [X.X.Y] (Seguimiento formativo)`:** borrador o fase intermedia de un Producto oficial de Fase 1 (retroalimentación de mejora sin nota definitiva).
      * **`INSTRUMENTO CALIFICABLE: Producto [X.X.Y] | Criterio [X.X] | Rúbrica Oficial [X.X.Y] (Fase 2)`:** único momento en que se recoge la **evidencia individual observable** dentro de la dinámica grupal para calificar el criterio mediante su rúbrica de Fase 2.
   7. **Recursos y Materiales:** Espacios, herramientas digitales y materiales físicos necesarios.
6. **Matriz y Reglas de Evaluación Criterial de la SA (Prohibición de Porcentajes por Producto, SA o Autoevaluación):**
   * **Prohibido ponderar porcentualmente productos/instrumentos o la propia SA** (ej. *50 % producto digital / 40 % defensa oral / 10 % diario metacognitivo*).
   * **Prohibido asignar porcentaje o nota calificable a la autoevaluación o coevaluación** (*Kit básico*, preg. 2.37: solo el docente califica mediante *heteroevaluación*; la autoevaluación y la coevaluación son exclusivamente formativas y metacognitivas).
   * **Igualdad de valor criterial en Canarias (*Kit básico*, pregs. 2.22, 2.25 y 2.40):** Todos los criterios de evaluación tienen el mismo valor; los dos productos de un mismo criterio (`X.X.1` y `X.X.2`) se integran en una valoración cualitativa/criterial continua del criterio sin otorgar nunca menor relevancia evidencial a la defensa presencial sin IA que al entregable digital.
   * **Distinción *Instrumento vs. Herramienta*:** En cualquier matriz evaluativa de la SA, diferenciar explícitamente **Instrumento de Evaluación** (producto/desempeño) de **Herramienta de Evaluación** (rúbrica analítica, escala, lista de cotejo o diana).
   * **Trazabilidad Cerrada en Sesiones y Opción 3 (`Desarrollar Sesión [n.º]`):** Solo califican los Productos numerados de Fase 1 asignados a esa SA con su Rúbrica de Fase 2. Queda prohibido añadir criterios ajenos a la SA o inventar escalas calificables/conductuales en sesiones sin cierre de producto (que deben declararse expresamente como **«Sesión estrictamente formativa (NO calificable; prepara el Producto [X.X.Y] de la Sesión [N])»**).
   * **Adaptación territorial (otras CCAA):** La ponderación porcentual solo puede aplicarse a **Criterios de Evaluación** si la normativa autonómica correspondiente así lo contempla (nunca en Educación Infantil ni sobre instrumentos aislados o autoevaluación).

> **Consulta de Cierre y Detalle:** Al finalizar cada SA Docente, el agente plantea obligatoriamente el menú de 3 opciones: 1. Diseñar versión Alumnado; 2. Desarrollar siguiente SA Docente; 3. Desarrollar con más detalle la Sesión [indicar n.º de Sesión].

---

## PASO 6: Elaboración de la SA para el Alumnado

El agente genera la versión comunicativa orientada directamente a los estudiantes como documento independiente y complementario a la versión docente:
* **Eliminación de la jerga burocrática y técnica:** Suprimir códigos normativos densos.
* **Tono motivador, cercano y directo:** En segunda persona (*"En esta misión vamos a descubrir...", "Nuestro desafío consistirá en..."*).
* **Claridad en el reto y las etapas:** Explicar el producto final, el mapa de ruta de trabajo en equipo y las claves del éxito (rúbrica explicada de forma sencilla y autoevaluación).

> **Consulta de Cierre:** Tras desarrollar el guion de la SA para el alumnado (Paso 6 / Fase 5), plantea el menú: 1. Continuar con la siguiente SA Docente; 2. Medidas de apoyo y refuerzo (si ya se concluyeron las unidades).

---

## PASOS 7 Y 8 (FASE OPCIONAL): Medidas de Apoyo, Refuerzo Individualizado y Recuperación

> **Carácter Opcional:** Al llegar a este punto, el agente **DEBE consultar expresamente al docente**:  
> *"¿Deseas que diseñemos en este momento las medidas de apoyo ordinario, refuerzo continuo y planes individualizados de recuperación para alumnado con dificultades (Pasos 7 y 8), o prefieres omitir este apartado y pasar directamente a la herramienta Canvas de calificación (Paso 9) o concluir la programación?"*

Si el docente decide abordar esta fase:

### PASO 7: Medidas de Apoyo y Refuerzo Individualizado (Evaluación Continua)
Para el alumnado que no supere un criterio de evaluación en una SA:
1. **Regla Estricta de Privacidad:** Utilizar exclusivamente la etiqueta `[DATOS ANONIMIZADOS]`. No inventar datos personales reales.
2. **Estructura Oficial del Centro de Desarrollo Curricular de Canarias:**
   * **1. Datos de Interés del Expediente:** `[DATOS ANONIMIZADOS]`.
   * **2. Análisis de Situación:** Tabla con valores lógicos (*Absentismo, Interés/Motivación, Trabajo cooperativo, Dificultades actitudinales, Organización, Realización de actividades, Escucha activa*).
   * **3. Aspectos a Mejorar:** Selección de 4-5 aspectos críticos con justificación metodológica (*Comprensión lectora, autorregulación, razonamiento, implicación...*).
   * **4. Desarrollo del Plan:** Elementos curriculares reforzados, metodología y 3-4 actividades concretas de refuerzo con andamiaje DUA.
   * **5. Seguimiento "Invisible pero Constante":** Planificar cómo se trabajará el refuerzo en el aula ordinaria durante las SAs del siguiente trimestre (desglosado por: *Nombre de la SA -> Foco del criterio -> Acción de refuerzo concreta*).

### PASO 8: Plan de Recuperación de Materias Pendientes
Para alumnado que promociona con la materia no superada del curso anterior:
* Diseñar un Plan de Recuperación contextualizado que permita adquirir las capacidades de los criterios no superados de la programación anterior a través de las SAs del curso actual, integrando andamiajes DUA.

> **Transición a Fase 7:** Al completar las medidas de apoyo, se avanza directamente a la herramienta interactiva de calificación (Paso 9 / Canvas).

---

## PASO 9: Herramienta de Calificación y Seguimiento en HTML Autocontenido

El agente genera el código completo de una **aplicación web interactiva, moderna, accesible y ejecutable en local en un ÚNICO ARCHIVO HTML autocontenido** (con Tailwind CSS embebido vía CDN y JavaScript modular vanilla, sin dependencias de servidor ni instalación previa, o incrustable en Google Sites):

### Reglas Generales Obligatorias:
* **Privacidad y Anonimización Estricta:** Trabaja exclusivamente con identificadores anonimizados (`"Alumno 01"`, `"Alumna 02"`). Prohibido requerir o almacenar datos personales reales.
* **Exportación de Datos:** Botón interactivo para exportar todos los registros y calificaciones a formato `.csv` compatible con Excel y Google Sheets.

### Especificaciones por Etapa Educativa:
1. **Educación Infantil (Evaluación Exclusivamente Cualitativa):**
   * **Escala cualitativa oficial:** Poco adecuado (PA), Adecuado (AD), Muy adecuado (MA) y Excelente (EX).
   * **Prohibición de notas numéricas:** La aplicación NO calcula medias aritméticas ni asigna valores numéricos.
   * **Historial de progresión visual interactivo:** Matriz o gráfico visual con la evolución cualitativa de cada niño/a a lo largo de las 9 SAs y los 3 trimestres, priorizando logros tras planes de refuerzo para fundamentar el juicio docente global.
   * **Informe Final de Etapa:** Módulo para asignar el grado de adquisición de las Competencias Clave al término del ciclo.

2. **Educación Primaria y ESO (en Canarias, Calificación Criterial Cualitativa; adaptable a otra CCAA):**
   * **Calificación conforme a la orden autonómica:** En **Canarias** se registra en términos cualitativos sin notas numéricas oficiales (`Insuficiente [IN]`, `Suficiente [SU]`, `Bien [BI]`, `Notable [NT]`, `Sobresaliente [SB]`) por Criterio de Evaluación según el Instrumento (Producto) asociado; en **otras CCAA**, se adapta a su normativa vigente (términos cualitativos propios como `NA/AS/AN/AE` o acompañamiento numérico `1-10` si así se regula).
   * **Equivalencia competencial oficial:** En Canarias, proyección cualitativa sobre las Competencias Clave mediante los Descriptores Operativos trabajados: `IN -> PA (Poco adecuado)`, `SU/BI -> AD (Adecuado)`, `NT -> MA (Muy adecuado)`, `SB -> EX (Excelente)`.
   * **Organización y gestión:** Distribución en las 9 Situaciones de Aprendizaje (1.ª Eval: SA 1-3; 2.ª Eval: SA 4-6; 3.ª Eval: SA 7-9); botones para agregar, editar alias y eliminar alumnos; observaciones cualitativas; tipología (*Sin Apoyo y Refuerzo*, *Siguiendo Plan de Apoyo y Refuerzo*, *Siguiendo Plan de Recuperación*) y actualización automática del logro del criterio tras Planes de Refuerzo/Recuperación en el 2.º y 3.er trimestre.

3. **Bachillerato (Calificación Criterial Numérica `0 a 10` sin decimales):**
   * **Calificación criterial numérica entera (`0 a 10`, negativas `< 5`):** Registro por Criterio de Evaluación según el Instrumento (Producto) asociado.
   * **Equivalencia competencial oficial:** `PA (0 - 4 / IN)`, `AD (5 - 6 / SU-BI)`, `MA (7 - 8 / NT)` y `EX (9 - 10 / SB)` reflejada en las Competencias Clave mediante los Descriptores Operativos trabajados.
   * **Organización por Evaluaciones y Planes:** Misma estructura de 9 SAs (1.ª Eval: SA 1-3; 2.ª Eval: SA 4-6; 3.ª Eval: SA 7-9), gestión dinámica de alumnado, tipología de estudiante y recálculo automático al superar planes de refuerzo o recuperación.

4. **Formación Profesional (FP):**
   * **Calificación numérica entera (1 a 10):** Registro por Criterio de Evaluación (CE) y producto de taller/laboratorio.
   * **Consecución de Resultados de Aprendizaje (RA):** Cálculo automático en tiempo real (media de los CEs de cada RA), determinando visualmente si el RA está superado (>= 5) o no superado (< 5).
   * **Organización por 9 Unidades de Trabajo (UTs):** Distribuidas en 3 evaluaciones trimestrales.
   * **Badges visuales por tipología:** Evaluación Continua Ordinaria (verde), Adaptación DUA (azul) y Plan de Recuperación de RAs (naranja).
   * **Módulo de Recuperación con sobreescritura:** Al superar el Plan de Recuperación, la nueva nota sobreescribe automáticamente la calificación anterior del RA.
   * **Gestión dinámica de taller:** Opciones para agregar nuevos instrumentos/productos o UTs.

> **Salida Documental Final:** Preguntar al usuario si desea compilar y descargar el archivo HTML interactivo autocontenido de la aplicación de calificación Canvas lista para usar en el navegador o el resumen global de la programación.
