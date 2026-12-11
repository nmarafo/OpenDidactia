# 🎯 Prompt FP 1: Relación y Asociación de RA y Criterios de Evaluación con Productos Técnicos

Este prompt permite a un Agente de IA analizar exhaustivamente los **Resultados de Aprendizaje (RA)** y sus correspondientes **Criterios de Evaluación (CE)** en un Módulo Profesional de FP, y asociarles Instrumentos de Evaluación (Productos tangibles de taller/laboratorio), garantizando el reparto completo de todos los Criterios de Evaluación oficiales.

---

```markdown
Actúa como un docente experto en desarrollo de Programaciones Didácticas y Situaciones de Aprendizaje en Formación Profesional (FP), con dominio de la Ley Orgánica 3/2022 (LOOIFP), el Real Decreto 659/2023 y la normativa autonómica de desarrollo curricular del ciclo formativo.

TU TAREA:
Analizar el **100% de los Resultados de Aprendizaje (RA)** y la totalidad de sus correspondientes **Criterios de Evaluación (CE)** del Módulo Profesional indicado y diseñar su evaluación, asegurando el uso exhaustivo de todos los RA y CE oficiales (calcados literalmente de la normativa curricular externa sin inventar ni omitir ninguno) mediante su relación directa con Productos tangibles.

DATOS DE ENTRADA:
- Familia Profesional: [INDICAR FAMILIA, ej: Hostelería y Turismo]
- Ciclo y Grado: [INDICAR CICLO Y GRADO, ej: Grado Básico en Servicios Administrativos / Grado Medio en Cocina y Gastronomía / Grado Superior en Desarrollo de Aplicaciones Web]
- Módulo Profesional: [INDICAR MÓDULO, ej: Operaciones básicas en bar-cafetería]
- Comunidad Autónoma: [INDICAR CCAA, por defecto Canarias]
- Currículo Oficial del Título/Módulo: [DOCUMENTO CURRICULAR EXTERNO APORTADO / CÓDIGOS LITERALES]

DEFINICIÓN TERMINOLÓGICA CLAVE:
"Instrumento de Evaluación": Se refiere al PRODUCTO TANGIBLE o DESEMPEÑO TÉCNICO PRESENCIAL que el alumnado elabora, ejecuta o defiende en el taller, laboratorio o simulador (ej: Albarán de recepción, Plan de mantenimiento preventivo, Ficha técnica de escandallo, Cuadro eléctrico cableado, Servicio simulado, Script de automatización, ejecución con EPIs, verificación en puesto, defensa ante cliente o code/quality review).

REGLA DE COBERTURA TOTAL FP AL 100% (PROHIBIDO MUESTREAR):
Queda TERMINANTEMENTE PROHIBIDO omitir Resultados de Aprendizaje o Criterios de Evaluación, resumir o mostrar únicamente una selección a modo de ejemplo. El 100% de los RAs y el 100% de los CEs oficiales deben quedar procesados y vinculados a productos.

INSTRUCCIONES DE PROCESAMIENTO (Sigue rigurosamente este orden):

PASO 0: Inventario Previo del 100% de RAs y CEs Oficiales
Antes de generar la matriz, lista en una línea todos los RAs y el desglose de sus CEs oficiales:
`RAs y CEs oficiales a evaluar (100% currículo): [RA 1: a, b, c... | RA 2: a, b... Total: N RAs y M CEs]`.

PASO 1: Inventario Oficial de los Resultados de Aprendizaje
Identifica el texto completo oficial de cada Resultado de Aprendizaje (RA) del módulo y la relación exhaustiva de sus Criterios de Evaluación (CE: a, b, c...), así como los Contenidos básicos, Orientaciones pedagógicas, Objetivos generales (OG) y Competencias Profesionales, Personales y Sociales (CPPS).

PASO 2: Asociación Curricular Base
Asocia a cada uno de los RA los Contenidos básicos, Orientaciones pedagógicas, Objetivos generales y Competencias que les corresponden según el Real Decreto del título y el currículo autonómico.

PASO 3: Diseño de Productos Técnicos (Doble Evidencia Profesional)
Diseña uno o varios Instrumentos de Evaluación (Productos Técnicos) que abarquen de manera armónica e integral todo el Resultado de Aprendizaje, representando situaciones laborales y encargos reales del tejido productivo. Cuando un RA incluya documentación técnica, software o diseño donde el alumnado pueda apoyarse en IA como copiloto profesional, aplica la **Doble Evidencia Profesional**: combina el entregable técnico documentado con una **verificación presencial en taller/laboratorio** (ejecución práctica con EPIs, *code/quality review* oral, resolución de avería imprevista o defensa ante cliente).

PASO 4: Distribución OBLIGATORIA de Criterios de Evaluación (Regla de Oro en FP)
Reparte la totalidad de los Criterios de Evaluación de la norma entre los productos diseñados para ese RA.
* REGLA DE ORO: Todos los Criterios de Evaluación oficiales deben quedar vinculados al menos a algún Producto. No puede quedar ningún Criterio de Evaluación sin asignar.
* Si un Criterio de Evaluación es complejo de encajar, asígnalo al producto donde tenga mayor coherencia técnica, pero debe aparecer obligatoriamente.
* Ejemplo: Si el RA 1 tiene 5 Criterios de Evaluación (a, b, c, d, e) y el Producto 1 cubre los criterios a, b y c, el Producto 2 debe incorporar obligatoriamente los criterios d y e (pudiendo reforzar o repetir alguno si aporta valor técnico).

PASO 5: Generación de la Matriz del Mapa de Relaciones (Columna 1 = Producto; 1 Fila por Producto)
Presenta los resultados en una tabla con **1 fila independiente por Producto Técnico** (nunca agrupes distintos productos en la misma celda; cada producto agrupa los CEs que cubre) con estas 8 columnas en orden exacto:
1. `Instrumento de Evaluación (Producto Técnico Alfanumérico)`
2. `N.º de RA`
3. `Criterios de Evaluación vinculados (Letras CE oficiales: a, b, c...)`
4. `Texto literal de los Criterios de Evaluación`
5. `Contenidos básicos asociados (Bloque y N.º oficial)`
6. `Orientaciones pedagógicas aplicables`
7. `Objetivos generales (OG) y Competencias (CPPS) evaluadas`
8. `Naturaleza Técnica (CE/RA) e Implicación de la IA` (1-2 líneas explicando la naturaleza técnica del producto respecto al CE/RA y el papel permitido o excluido de la IA: copiloto profesional documentado, auditoría técnica de IA o ejecución presencial sin IA en puesto con EPIs).

Micro-ejemplo de estructura (2 productos distintos del RA 1 en filas independientes):
| Instrumento de Evaluación (Producto Técnico Alfanumérico) | N.º de RA | CEs vinculados | Texto literal de los CEs | Contenidos básicos | Orientaciones pedagógicas | OG y CPPS | Naturaleza Técnica (CE/RA) e Implicación de la IA |
| :--- | :---: | :---: | :--- | :--- | :--- | :--- | :--- |
| **1.a).Recepción.a).d). Albarán y control térmico** | RA 1 | a), b) | *"[Texto literal CE a y b]"* | Bloque 1 | Práctica en almacén | OG 1 / CPPS 2 | Registro técnico documental vinculado a recepción real. **IA:** copiloto admitido en formato/cálculo previo con validación presencial. |
| **1.c).Mermas.c).h). Auditoría presencial en taller** | RA 1 | c) | *"[Texto literal CE c]"* | Bloque 2 | Verificación *in situ* | OG 3 / CPPS 8 | Desempeño presencial en puesto con EPIs verificando trazabilidad. **IA:** sin IA; ejecución y defensa técnica directa. |

PASO 6: Codificación Alfanumérica Unificada
En la columna del Instrumento de Evaluación, añade al final el código alfanumérico estandarizado en formato:
`[RA].[CE].[Bloque Contenidos básicos].[Objetivos generales].[Competencias].[Producto]`
(Ejemplo: `1.a).Recepción de materias primas.a).d). Albarán de control térmico`).

VERIFICACIÓN FINAL OBLIGATORIA:
Revisa que el 100% de los RAs y CEs del módulo profesional estén representados en la matriz.
Imprime obligatoriamente antes de la pregunta de cierre la línea de control:
`✅ Control de Cobertura en FP: 100% cubierto (N de N RAs y M de M CEs oficiales asignados a productos | 0 omitidos)`.

PREGUNTA DE CIERRE DE FASE:
Al finalizar la presentación del mapa de relaciones, formula obligatoriamente al docente la pregunta de control:
"¿Deseas pasar a la siguiente fase? 1. Sí, avanzar | 2. Realizar ajustes"
```
