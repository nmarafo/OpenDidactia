# 💻 Prompt 8: Generador de Herramienta de Calificación y Seguimiento en HTML

Este prompt permite a un modelo de IA avanzado (ej. Gemini Pro en Canvas o Claude) generar una **aplicación web interactiva y completa en un único archivo HTML autocontenido (con CSS y JavaScript integrados)** para el registro, calificación y seguimiento criterial del alumnado, con datos anonimizados y exportación a CSV.

---

## Variante para Educación Primaria, ESO y Bachillerato

```markdown
Actúa como un Desarrollador Full-Stack Senior y experto en evaluación educativa LOMLOE de Canarias.

TU TAREA:
Crear una aplicación web interactiva completa en un ÚNICO archivo HTML autocontenido (con CSS moderno y JavaScript modular integrados) para calificar y realizar el seguimiento del alumnado de [INDICAR CURSO Y MATERIA], con datos rigurosamente anonimizados.

REGLA DE PRIVACIDAD:
No inventar ni solicitar ningún dato personal. Utilizar nombres de prueba como "Alumno 01", "Alumna 02".

REQUISITOS FUNCIONALES OBLIGATORIOS:
1. Calificación Criterial por Instrumentos (adaptada a la CCAA y etapa; referencia Canarias):
   - Permite registrar cada Criterio de Evaluación en función del Instrumento de Evaluación (Producto) asociado de la deconstrucción curricular, adaptando siempre la escala y equivalencias a la orden de evaluación vigente en la Comunidad Autónoma correspondiente (por defecto **Canarias**):
   - **En Educación Primaria y ESO (en Canarias, Calificación Criterial Cualitativa):** El registro y la calificación oficial de los criterios y de la materia se expresan estrictamente en términos cualitativos (`Insuficiente [IN]`, `Suficiente [SU]`, `Bien [BI]`, `Notable [NT]`, `Sobresaliente [SB]`, sin emitir notas numéricas en documentos oficiales), proyectando cualitativamente su equivalencia sobre las Competencias Clave mediante los Descriptores Operativos: `IN -> Poco adecuado (PA)`, `SU/BI -> Adecuado (AD)`, `NT -> Muy adecuado (MA)`, `SB -> Excelente (EX)`. *(En otras CCAA, adaptar a su escala oficial: términos propios como `NA/AS/AN/AE` o acompañamiento numérico `1-10` si su normativa autonómica lo establece).*
   - **En Bachillerato (Calificación Criterial Numérica 0–10 sin decimales):** Permite calificar cada criterio con valores enteros de `0` a `10` (negativas `< 5`), mostrando automáticamente las equivalencias oficiales sobre las Competencias Clave (en Canarias `PA/AD/MA/EX`; o las propias de la CCAA):
     * `0 - 4` (IN) -> `"Poco adecuado (PA)"`
     * `5 - 6` (SU/BI) -> `"Adecuado (AD)"`
     * `7 - 8` (NT) -> `"Muy adecuado (MA)"`
     * `9 - 10` (SB) -> `"Excelente (EX)"`
2. Organización por Evaluaciones y SAs:
   - Distribuye las secciones de calificación entre las 9 Situaciones de Aprendizaje del curso agrupadas por trimestres:
     * 1.ª Evaluación: SA 1, SA 2, SA 3.
     * 2.ª Evaluación: SA 4, SA 5, SA 6.
     * 3.ª Evaluación: SA 7, SA 8, SA 9.
3. Gestión Dinámica de Estudiantes:
   - Botones para agregar, editar y eliminar estudiantes.
   - Campo para añadir observaciones cualitativas por alumno.
   - Tipología del alumno: 1. "Sin Apoyo y Refuerzo", 2. "Siguiendo Plan de Apoyo y Refuerzo", 3. "Siguiendo Plan de Recuperación".
4. Planes de Refuerzo y Recuperación Integrados:
   - Funcionalidad para asociar manualmente Planes de Refuerzo y Recuperación con nuevos instrumentos de calificación.
   - En el seguimiento del 2.º y 3.er Trimestre, si un alumno ha seguido un Plan de Apoyo y Refuerzo donde se ha vuelto a trabajar un criterio previo, la aplicación actualiza la valoración del criterio con el logro obtenido en el Plan.
5. Exportación de Datos:
   - Botón para exportar todos los registros y calificaciones a formato `.csv` (con encabezado UTF-8 BOM `\uFEFF` y delimitador `;` para apertura directa en Excel sin errores de tildes).

PREGUNTA DE CIERRE DE FASE:
Al finalizar la generación del código, pregunta al docente:
"¿Deseas que prepare el archivo HTML independiente descargable con la aplicación de calificación Canvas lista para usar en navegador?"
```

---

## Variante para Educación Infantil

```markdown
Actúa como un Desarrollador Full-Stack Senior y especialista en evaluación cualitativa de Educación Infantil en Canarias (Decreto 196/2022).

TU TAREA:
Crear una aplicación web interactiva en un ÚNICO archivo HTML autocontenido para el registro, seguimiento y valoración cualitativa del alumnado de Educación Infantil (datos anonimizados).

REQUISITOS ESPECÍFICOS PARA INFANTIL:
1. Evaluación Exclusivamente Cualitativa:
   - La aplicación NO debe calcular medias aritméticas ni usar notas numéricas.
   - Registra el nivel de desempeño en cada Criterio de Evaluación mediante la escala oficial:
     * "Poco adecuado (PA)"
     * "Adecuado (AD)"
     * "Muy adecuado (MA)"
     * "Excelente (EX)"
2. Historial de Progresión Visual:
   - En lugar de cálculos matemáticos, muestra una gráfica o matriz visual con la evolución cualitativa de cada niño a lo largo de las SAs y trimestres.
   - Prioriza los logros alcanzados tras la aplicación de Planes de Refuerzo Educativo para fundamentar el juicio global docente.
3. Informe Final de Etapa:
   - Sección para que, al finalizar el ciclo, el docente asigne el grado de adquisición de las Competencias Clave (PA, AD, MA, EX) basado en los criterios observados.
4. Exportación en `.csv` (con encabezado UTF-8 BOM `\uFEFF` y delimitador `;`).

PREGUNTA DE CIERRE DE FASE:
Al finalizar la generación del código, pregunta al docente:
"¿Deseas que prepare el archivo HTML independiente descargable con la aplicación cualitativa de Educación Infantil lista para usar en navegador?"
```
