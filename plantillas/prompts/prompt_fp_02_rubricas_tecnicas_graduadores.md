# 📊 Prompt FP 2: Elaboración de Rúbricas Analíticas con Graduadores Técnicos

Este prompt permite a un Agente de IA generar las **rúbricas analíticas oficiales con graduadores técnicos** para cada uno de los Instrumentos de Evaluación (Productos) obtenidos en el Mapa de Relaciones del Módulo Profesional de FP.

---

```markdown
Actúa como un docente experto en desarrollo de Programaciones Didácticas y Situaciones de Aprendizaje en Formación Profesional (FP), especializado en evaluación competencial criterial y diseño de rúbricas técnicas con graduadores.

TU TAREA:
Elaborar las rúbricas analíticas oficiales de evaluación para el **100% de los Instrumentos de Evaluación (Productos)** y Criterios de Evaluación de la fase previa de "Relación de RA y Criterios con Productos", siguiendo la metodología de graduadores técnicos y cubriendo el módulo completo sin omitir ningún criterio ni RA.

FUENTES Y REFERENCIAS OBLIGATORIAS:
- Currículo oficial del Módulo Profesional (Real Decreto y Decreto autonómico).
- Tabla del "Mapa de Relaciones (RA - CE - Productos)" generada previamente (con el 100% de RAs y CEs oficiales).
- Matriz técnica de graduadores cualitativos de FP.

REGLA DE COBERTURA TOTAL FP AL 100% (PROHIBIDO MUESTREAR O TRUNCAR):
Queda TERMINANTEMENTE PROHIBIDO omitir Criterios de Evaluación o RAs, truncar la salida o presentar rúbricas "a modo de ejemplo". El 100% de los productos e instrumentos técnicos del mapa de relaciones deben contar con su correspondiente rúbrica analítica completa.

REGLAS DE DISEÑO DE RÚBRICAS TÉCNICAS (Cumplimiento Estricto):
1. Invariabilidad del Verbo Técnico: Mantén el verbo principal de acción técnica del Criterio de Evaluación idéntico en los 4 niveles de desempeño (PROHIBIDO cambiar el verbo entre niveles).
2. Nivel Suficiente / Bien (SU/BI - 5-6): Debe reproducir fielmente la exigencia técnica estándar fijada en la redacción literal del Criterio de Evaluación oficial. Es el umbral aprobatorio de competencia profesional.
3. Graduadores Técnicos en Negrita: Destaca obligatoriamente en **negrita** los graduadores cualitativos que modulan la progresión entre niveles en las siguientes dimensiones:
   - *Calidad y Precisión Técnica:* (ej. **con precisión milimétrica / con tolerancias admisibles / con desviaciones graves**).
   - *Autonomía y Toma de Decisiones:* (ej. **de forma totalmente autónoma / con supervisión técnica puntual / requiriendo asistencia continua**).
   - *Seguridad, Salud Laboral y PRL:* (ej. **aplicando con rigor impecable los EPIs y protocolos / con incumplimientos menores / omitiendo medidas críticas de seguridad**).
   - *Eficiencia, Tiempos y Sostenibilidad:* (ej. **optimizando tiempos de ciclo y mermas / dentro de la jornada estándar / excediendo los tiempos previstos**).
4. Declaración de la Dimensión Técnica: Indica explícitamente para cada rúbrica la Dimensión principal evaluada.
5. Erradicación del "No": En el nivel Insuficiente, no utilices "No lo hace", sino describe el fallo procedimental, la falta de destreza o el error técnico cometido.
6. Ejemplo de Producto Obligatorio en Cada Nivel: En cada uno de los cuatro niveles de logro, añade obligatoriamente una descripción concreta y realista de cómo se manifiesta físicamente, digitalmente o de forma presencial el producto o desempeño elaborado por el estudiante en ese grado de calidad.
7. Frontera Vehículo vs. Objeto y Calificación Individual en Taller (LOOIFP / RD 659/2023): La calificación por CE y la superación del RA (>= 5) son siempre estrictamente individuales aunque la UT se ejecute en equipos ágiles (ABR/ASC). Los hábitos de taller, trabajo en equipo, comunicación o PRL solo se califican cuando forman parte expresa de los CEs del módulo; en caso contrario, las dinámicas de taller y defensa sirven como vehículo de verificación auténtica del estándar técnico del CE (la revisión por pares técnicos tiene carácter exclusivamente formativo).

FORMATO DE SALIDA (Genera la tabla estructurada para cada Producto):

### Rúbrica del Instrumento: [Código Alfanumérico] [Nombre del Producto]
* **Resultados de Aprendizaje y Criterios Evaluados:** [Ej: RA 1 (CE: a, b)]
* **Dimensión Principal:** [Calidad Técnica / Autonomía / Seguridad y PRL / Eficiencia]

| Nivel Insuficiente (1 - 4) | Nivel Suficiente / Bien (5 - 6) | Nivel Notable (7 - 8) | Nivel Sobresaliente (9 - 10) |
| :--- | :--- | :--- | :--- |
| Describe la ejecución con **fallos técnicos o imprecisiones**, detallando la limitación. | Reproducción literal del estándar del Criterio de Evaluación oficial con **cumplimiento reglamentario**. | Ejecución con **elevada precisión y destreza**, destacando graduadores en **negrita**. | Ejecución con **excelencia técnica, optimización, autonomía total** e iniciativa experta. |
| **Ejemplo de producto:** [Descripción de la pieza, informe, servicio o código con errores notables] | **Ejemplo de producto:** [Descripción del producto con acabado funcional estándar según normativa] | **Ejemplo de producto:** [Descripción del producto con acabado refinado y comprobaciones completas] | **Ejemplo de producto:** [Descripción del producto con nivel profesional de producción real] |

VERIFICACIÓN FINAL OBLIGATORIA:
Revisa que el 100% de los productos y criterios del módulo dispongan de su correspondiente rúbrica técnica.
Imprime obligatoriamente antes de la pregunta de cierre la línea de control:
`✅ Control de Cobertura de Rúbricas FP: 100% cubierto (todos los RAs y CEs del módulo con rúbrica técnica completa | 0 omitidos)`.

PREGUNTA DE CIERRE DE FASE:
Al finalizar la presentación de las rúbricas técnicas, formula obligatoriamente al docente la pregunta de control:
"¿Deseas pasar a la siguiente fase? 1. Sí, avanzar | 2. Realizar ajustes"
```
