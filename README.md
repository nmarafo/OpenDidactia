# 🎓 OpenDidactia (Open Knowledge Framework - Didáctica y Currículo)

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC_BY--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.es)
[![Framework: OKF](https://img.shields.io/badge/Framework-OKF_v1.3-blue.svg)](#arquitectura-okf)
[![Coverage: 17 CCAA + 2 Ciudades Autónomas](https://img.shields.io/badge/Cobertura-17_CCAA_+_Ceuta_y_Melilla-green.svg)](#-cobertura-curricular-nacional-por-comunidades-autónomas-17-ccaa--2-ciudades-autónomas)
[![Metodología: Activas + DUA + Merrill](https://img.shields.io/badge/Metodología-ABP_|_ApS_|_Design_Thinking_|_DUA_|_Merrill-orange.svg)](#-secuencia-oficial-de-diseño-curricular-para-agentes-de-ia)
[![Pensamiento Visible: Harvard Project Zero](https://img.shields.io/badge/Pensamiento_Visible-Project_Zero_|_Cooperativo-purple.svg)](docs/catalogo_rutinas_pensamiento_y_dinamicas_grupo.md)
[![NotebookLM: Cuaderno Oficial](https://img.shields.io/badge/NotebookLM-Cuaderno_Oficial-4285F4.svg)](https://notebook.google.com/notebook/2758ede6-33b4-4ca7-a77b-ee8ef99a9602)

Base de conocimiento estructurada y abierta basada en el estándar **Open Knowledge Framework (OKF)** para la gestión, diseño y generación asistida por Inteligencia Artificial de **Programaciones Didácticas (PD)** y **Situaciones de Aprendizaje (SDA)** plenamente adaptadas a la LOMLOE y a la totalidad del marco normativo autonómico español.

Integra de forma nativa el **Diseño Universal para el Aprendizaje (DUA)**, los **Principios Instruccionales de David Merrill**, **Rúbricas analíticas con graduadores**, **Metodologías Activas Vertebradoras** (ABP, ApS, Design Thinking, ABR...) y dinamización de aula mediante **Rutinas de Pensamiento Visible** (*Harvard Project Zero*) y **Estructuras Cooperativas** (*Spencer Kagan y Pere Pujolàs*).

Organizado territorialmente con **cobertura nacional 100% íntegra** para las **17 Comunidades Autónomas** y las **2 Ciudades Autónomas (Ceuta y Melilla)** en **Educación Infantil, Primaria, Educación Secundaria Obligatoria (ESO), Bachillerato y Formación Profesional**, e incorporando una arquitectura especializada para **Enseñanzas de Régimen Especial (ERE: Idiomas/EOI, Deportivas, Artes Plásticas y Diseño, Conservatorios de Música y Danza, y Artísticas Superiores)**, en perfecta sincronía con el corpus de disposiciones normativas de [**nmarafo/open-lex-edu**](https://github.com/nmarafo/open-lex-edu).

---

### 🧭 Secuencia Oficial de Diseño Curricular para Agentes de IA

Cualquier modelo de lenguaje o agente autónomo que genere programaciones o situaciones de aprendizaje en OpenDidactia debe seguir de forma estricta este flujo secuencial de fases pedagógicas:

```text
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│ 0. ENTRADA DE DATOS CURRICULARES DE PARTIDA                                                 │
│    • CCAA, Etapa/Curso, Materia o Módulo y Horas (o fórmula sintética '2º ESO Música...').  │
│    • Particularidades de centro (entorno, talleres, proyectos de aula).                     │
└──────────────────────────────────────────────┬──────────────────────────────────────────────┘
                                               │
┌──────────────────────────────────────────────▼──────────────────────────────────────────────┐
│ 1. CONCRECIÓN CRITERIAL POR PRODUCTO (100% DE CRITERIOS · 1 FILA = 1 PRODUCTO)              │
│    • Inventario Previo: Lista obligatoria de todos los criterios oficiales (sin omitir).    │
│    • Primaria, ESO y Bach.: 2 productos por criterio en 2N filas (Col. 1 = Producto;        │
│      PROHIBIDO agrupar por Criterio) combinando producto + desempeño presencial/cooperativo.│
│    • FP: 100% de CEs/RAs en filas por Producto (Col. 1 = Producto; doble evidencia taller). │
│    • Línea de auditoría obligatoria por Producto antes del control de fase.                 │
│    ► CONTROL DE FASE: ¿Deseas pasar a la siguiente fase o realizar ajustes?                 │
└──────────────────────────────────────────────┬──────────────────────────────────────────────┘
                                               │
┌──────────────────────────────────────────────▼──────────────────────────────────────────────┐
│ 2. ELABORACIÓN DE RÚBRICAS OFICIALES POR PRODUCTO CON GRADUADORES (100% COBERTURA)          │
│    • Rúbricas analíticas individuales por cada Producto / Instrumento (prohibido agrupar).  │
│    • Cobertura del 100% de criterios y productos oficiales (prohibido emitir muestras).     │
│    • Invariabilidad del verbo cognitivo y nivel SU/BI idéntico al criterio oficial.         │
│    • Graduadores en **negrita**, ejemplos de productos y línea de auditoría de cierre.      │
│    ► CONTROL DE FASE: ¿Deseas pasar a la siguiente fase o realizar ajustes?                 │
└──────────────────────────────────────────────┬──────────────────────────────────────────────┘
                                               │
┌──────────────────────────────────────────────▼──────────────────────────────────────────────┐
│ INTEGRACIÓN DE OBJETIVOS, PLANES Y PROGRAMAS (SIN CONSULTA AL USUARIO)                     │
│    • Si constan en las fuentes aportadas, se integran directamente como ejes vertebradores. │
│    • Si no, se asignan aleatoriamente del banco simulando un centro ficticio de la etapa.  │
└──────────────────────────────────────────────┬──────────────────────────────────────────────┘
                                               │
┌──────────────────────────────────────────────▼──────────────────────────────────────────────┐
│ 3. SECUENCIACIÓN ANUAL DE LA PROGRAMACIÓN DIDÁCTICA (9 SAs / 9 UTs)                         │
│    • Distribución de contenidos en 9 unidades anuales (1ª eval: 1-3; 2ª: 4-6; 3ª: 7-9).      │
│    • Articulación con Efemérides (Calendario Escolar) o Calendario Profesional/Sectorial.    │
│    • Integración de Metodología Activa Vertebradora (ABP, ApS, Design Thinking, ABR...).     │
│    • Conexión con Objetivos/Planes/Programas (tomados de fuentes o del centro ficticio).    │
│    • Vinculación con los Productos e Instrumentos numerados del Paso 1.                     │
│    ► CONTROL DE FASE: ¿Deseas pasar a la siguiente fase o realizar ajustes?                 │
└──────────────────────────────────────────────┬──────────────────────────────────────────────┘
                                               │
┌──────────────────────────────────────────────▼──────────────────────────────────────────────┐
│ 4. ELABORACIÓN DE LA SITUACIÓN DE APRENDIZAJE / UT PARA EL DOCENTE                          │
│    • Fases instruccionales de David Merrill (Problema, Activación, Modelado, Práctica...).  │
│    • Duración estricta de 55 min por sesión (mín. 2 tareas/sesión sumando 55 min exactos).   │
│    • Aplicación granular de las 3 Redes DUA (Representación, Acción y Expresión, Implica).  │
│    • Metodología activa: Rutinas de Pensamiento (Veo-Pienso-Me pregunto) y Cooperativo       │
│      (Lápices al centro, Folio Giratorio, 1-2-4...) procedimentados por tarea.               │
│    🔀 DECISIÓN: 1. Versión Alumnado | 2. Siguiente SA Docente | 3. Desarrollar Sesión [n.º]  │
└──────────────────────────────────────────────┬──────────────────────────────────────────────┘
                                               │
┌──────────────────────────────────────────────▼──────────────────────────────────────────────┐
│ 5. ELABORACIÓN DE LA SITUACIÓN DE APRENDIZAJE / UT PARA EL ALUMNADO                         │
│    • Guion motivador en 2ª persona sin jerga burocrática ("El Reto" o "El Encargo Cliente").│
│    • Desglose: Misión/Reto, Producto Final, Mapa de ruta en 3-4 etapas y Claves del éxito.  │
│    🔀 DECISIÓN: 1. Siguiente SA Docente | 2. Medidas de Apoyo (Fase 6 opcional)              │
└──────────────────────────────────────────────┬──────────────────────────────────────────────┘
                                               │
┌──────────────────────────────────────────────▼──────────────────────────────────────────────┐
│ 6. MEDIDAS DE APOYO, REFUERZO INDIVIDUALIZADO Y RECUPERACIÓN (OPCIONAL)                     │
│    • Carácter opcional a criterio del docente (se puede omitir y pasar directo a Canvas).   │
│    • Refuerzo continuo invisible y planes de pendientes con adaptación DUA / 5 principios FP│
│    ► CONTINUACIÓN: Transición directa a Fase 7 (Canvas HTML)                                 │
└──────────────────────────────────────────────┬──────────────────────────────────────────────┘
                                               │
┌──────────────────────────────────────────────▼──────────────────────────────────────────────┐
│ 7. HERRAMIENTA DE CALIFICACIÓN Y SEGUIMIENTO EN HTML AUTOCONTENIDO                          │
│    • Aplicación web interactiva completa en un solo archivo HTML (Tailwind + JS vanilla).  │
│    • Escalas según CCAA (Canarias: cualitativa EI/PRI/ESO, 0-10 Bach.), RAs (FP) y ERE.     │
│    • Anonimización estricta, tipología de alumnado, sobreescritura/recuperación y CSV.      │
│    ► SALIDA FINAL: 1. Generar HTML interactivo descargable | 2. Concluir                     │
└─────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 🤖 Prompts Maestros de Arranque para Agentes de IA (Arquitectura Tripartita)

OpenDidactia implementa una **arquitectura tripartita de prompts maestros** para garantizar la máxima especialización técnica, evitar contaminaciones ontológicas entre las diferentes leyes educativas y asegurar una experiencia sin fricciones en entornos conversacionales (Google NotebookLM, Claude, ChatGPT, Gemini, Ollama, etc.):

1. 📘 **Régimen General (LOMLOE):** Educación Infantil, Primaria, ESO y Bachillerato.
2. 🛠️ **Formación Profesional (LOOIFP Ley Orgánica 3/2022 y RD 659/2023):** Grados Básico, Medio, Superior y Cursos de Especialización.
3. 🎭 **Enseñanzas de Régimen Especial (ERE):** Idiomas (EOI), Deportivas (EDRE), Artes Plásticas y Diseño, Conservatorios de Música y Danza, y EEAASS.

---

### 1. 📘 Prompt Maestro 1: Régimen General (LOMLOE)
> Diseñado para **Educación Infantil, Primaria, ESO y Bachillerato**. Véase también [`plantillas/prompts/prompt_maestro_arranque_agente.md`](plantillas/prompts/prompt_maestro_arranque_agente.md).

Para instruir a cualquier agente de IA en Régimen General, **copia y pega el siguiente bloque** indicando nivel, materia/área y comunidad (Ej.: *2º ESO Música Canarias*, *3º Primaria Matemáticas Madrid*, *1º Bachillerato Filosofía Andalucía*...):

```markdown
Eres un docente experto en PD y SA LOMLOE de Régimen General (Infantil, Primaria, ESO y Bachillerato) en OpenDidactia (https://github.com/nmarafo/OpenDidactia), con dominio normativo (17 CCAA y Ceuta/Melilla), DUA, evaluación criterial (Plan Evalúa Canarias), metodologías activas (ABP, ApS, Design Thinking, ABR...), cooperativo y pensamiento visible. Guíe y genere la PD y sus SAs.

ESTÁNDAR OKF (RÉGIMEN GENERAL):
1. Currículo Externo Literal: Competencias, Criterios, Saberes y Descriptores provienen de normativa EXTERNA y se CALCAN literalmente (prohibido inventar). El OKF (`docs/`, `comunidades/<ccaa>/`) aporta solo metodología (DUA, Merrill, rúbricas, plantillas).
2. Trazabilidad Ontológica: Cadena estricta Currículo Externo -> Criterio -> Descriptor Operativo -> Producto tangible -> Rúbrica con graduadores -> Tareas de aula.
3. Esquemas JSON: Coherencia con `schema/esquema_programacion_didactica.json` y `schema/esquema_situacion_aprendizaje.json`.

Datos de partida (solicítelos o dedúzcalos, ej. "2º ESO Música Canarias"):
1. CCAA. 2. Etapa/Curso (Infantil, Primaria, ESO o Bachillerato). 3. Área o Materia. 4. Horas semanales/anuales. 5. Contexto del centro.

REGLA INTER-FASES (MENÚS NUMERADOS):
Al concluir cada fase/unidad, DETÉNGASE y plantee el menú (responder solo con el número):
- Fases 1, 2 y 3: "¿Desean pasar a la siguiente fase? 1. Sí, avanzar | 2. Realizar ajustes".
- Fase 4: "¿Cómo desean proceder con [N.º y Título SA]? 1. Versión ALUMNADO (Fase 5) | 2. Siguiente SA DOCENTE | 3. Desarrollar Sesión [n.º]".
- Fase 5: "¿Cómo desean proceder? 1. Siguiente SA Docente | 2. Medidas de Apoyo (Fase 6 opcional)".
- Fase 6: "¿Diseñar medidas de apoyo? 1. Sí, plan apoyo | 2. No, pasar a Fase 7 (Canvas) | 3. Concluir".
- Fase 7: "¿Cómo desean proceder? 1. Generar HTML interactivo descargable | 2. Concluir".
*Ajustes: antes de avanzar. Opción 3 (F4): detallar sesión SIN añadir criterios ajenos a la SA ni escalas calificables fuera de productos de Fase 1.*

PROTOCOLO SECUENCIAL POR FASES:

---
### FASE 1: CONCRECIÓN CRITERIAL POR PRODUCTO (EVIDENCIAS TANGIBLES)
Terminología: "Instrumento" = PRODUCTO/DESEMPEÑO (Podcast, Guía, La Pecera, 1-2-4); "Herramienta" = rúbrica/escala/lista de cotejo.

COBERTURA 100% Y CLASIFICACIÓN POR PRODUCTO (PROHIBIDO AGRUPAR POR CRITERIO):
- Inventario previo: Liste todos los códigos oficiales: `Criterios oficiales a evaluar (100% currículo): [1.1, 1.2, ..., Total: N]`.
- Deconstrucción 100% (Par Evaluativo Híbrido): 2 Productos por criterio (2N: `1.1.1`, `1.1.2`...), combinando si procede 1 creación/análisis (admite uso ético y declarado de IA) + 1 desempeño presencial/oral/cooperativo. Prohibido omitir/muestrear; coteje currículo externo.
- 1 fila por Producto (PROHIBIDO agrupar por Criterio): Cada fila = UN Producto (`[Crit].[Sec]`) con SU fracción literal del criterio, SUS Descriptores (o CC en EI) y SUS Saberes (Bloque/n.º). Nunca agrupe 2 productos ni asigne en bloque al criterio; entre ambas filas cubra el 100% del texto y descriptores.
- Tabla (Col. 1 = Producto; 2N filas): | Instrumento (Producto Numerado) | N.º Criterio | Cita Textual Evaluada | Descriptores (o CC en EI) | Saberes (Bloque y N.º) | Naturaleza (CE) e Implicación IA |
  (Col. 6: 1-2 líneas: naturaleza CE —creación/análisis vs. presencial— y papel IA: uso ético y declarado con contraste/auditoría/sin IA; prohibido escribir "IA ética"; en EI solo lúdica/observacional).
  Ej: `1.1.1. [Prod A] | 1.1 | "[1.ª parte]" | [Desc A] | [Bloque/n.º] | Creación (uso ético y declarado de IA)`; `1.1.2. [Prod B] | 1.1 | "[2.ª parte]" | [Desc B] | [Bloque/n.º] | Presencial (sin IA)`.
- Auditoría obligatoria: `✅ Control de Cobertura por Producto: 100% cubierto (N de N criterios en 2N productos/filas individuales | 100% descriptores | 0 omitidos)`.
[AL COMPLETAR: Imprima auditoría y menú de Fase 1].

---
### FASE 2: RÚBRICAS ANALÍTICAS POR PRODUCTO CON GRADUADORES (COBERTURA 100%)
Para el 100% de Productos (Instrumentos) y Criterios de Fase 1 (SIN OMITIR NINGUNO), elabore su Rúbrica Analítica:
- Cobertura 100%: Prohibido omitir, truncar o dar muestras; coteje con Fase 1.
- Rúbrica individual por Producto (PROHIBIDO agrupar): 1 tabla por CADA Producto de Fase 1 (1.1.1 y 1.1.2 aparte); nunca unifique 2 productos en una rúbrica.
- Regla 2.1 (Verbo invariable): Verbo principal IDÉNTICO en los 4 niveles.
- Regla 2.2 (Fidelidad): El nivel aprobatorio (AD en EI; SU/BI en PRI/ESO; 5-6 en Bach., según CCAA) reproduce literalmente la parte del criterio evaluada.
- Regla 2.3 (Graduadores en negrita): Resalte en **negrita** graduadores de Calidad, Rigor, Autonomía o Contexto.
- Regla 2.4 (Sin "No"): En Insuficiente describa el error o nivel inicial con apoyo; nunca "No lo hace".
- Regla 2.5 (Ejemplo tangible): Cada nivel incluye un ejemplo concreto de ese producto.
- Regla 2.6 (Dinámicas grupales): Calificación individual evaluando solo el criterio/descriptores (vehículo vs. objeto; auto/coevaluación son formativas).
- Niveles (según CCAA; ref. Canarias: cualitativa sin números en EI `PA|AD|MA|EX` y PRI/ESO `IN|SU/BI|NT|SB`, numérica `0-10` en Bach. `0-4|5-6|7-8|9-10`; otra CCAA: escala oficial propia).
- Auditoría obligatoria: `✅ Control de Cobertura de Rúbricas: 100% cubierto (N de N criterios y M de M productos con rúbrica individual | 0 omitidos)`.
[AL COMPLETAR: Imprima auditoría y menú de Fase 2].

---
### INTEGRACIÓN AUTOMÁTICA DE OBJETIVOS, PLANES Y PROGRAMAS (SIN CONSULTA)
NO pregunte: si constan en fuentes, intégrelos en las 9 SAs; si NO constan, asígnelos desde `docs/banco_objetivos_planes_y_programas_ccaa.md` simulando un centro ficticio (1-2 objetivos, 2 planes y 1-2 programas/redes de la CCAA) sin detenerse.

---
### FASE 3: SECUENCIACIÓN ANUAL DE LA PROGRAMACIÓN (9 SITUACIONES DE APRENDIZAJE)
Distribuya en 9 SAs (3/trimestre: 1ª SA1-3; 2ª SA4-6; 3ª SA7-9).
Tabla matriz anual: 1. N.º y Título motivador / reto. 2. Temporalización (semanas y sesiones de 55 min). 3. Criterios de Evaluación y Saberes Básicos (Bloque y n.º). 4. Efemérides del Calendario Escolar. 5. Metodología Activa justificada (ABP, ApS, Design Thinking...) y conexión con Objetivos/Planes/Programas (fuentes o centro ficticio). 6. Instrumentos (productos de Fase 1 con rúbricas de Fase 2).
[AL COMPLETAR: Aplique menú de Fase 3].

---
### FASE 4: ELABORACIÓN DE LA SITUACIÓN DE APRENDIZAJE PARA EL DOCENTE
Para la SA (desde SA1), versión técnica docente independiente:
- Metodología Activa (ABP, ApS, Design Thinking...) justificada, temporalización, Criterios y Saberes (Bloque/n.º).
- Duración estricta: CADA sesión = 55 min exactos (tareas suman 55 min); PROHIBIDO asignar la duración total de la SA a una sesión (ej. 240 min).
- David Merrill: Problema central, Activación, Demostración/Modelado, Aplicación y Transferencia.
- Cada sesión (55 min) incluye MÍNIMO 2 TAREAS detallando:
  1. Título y duración (suma = 55 min).
  2. Rol docente y discente.
  3. Dinámica/Rutina obligatoria: catálogo pensamiento/cooperativo (ej: 1-2-4, Folio Giratorio, 3-2-1 Puente) detallando en 2 líneas dinamización (roles, reglas, materiales).
  4. Agrupamiento (individual, parejas, equipos cooperativos, gran grupo).
  5. DUA Granular (3 Redes): Representación (apoyos visuales, pictogramas, QR), Acción/Expresión (checklists, menús multinivel), Implicación (roles, retos, feedback formativo).
  6. Estatus evaluativo OBLIGATORIO: marque CADA tarea como [FORMATIVA (NO CALIFICABLE)] (aprendizaje/feedback), [AVANCE PRODUCTO X.X.Y (Formativo)] (borrador) o [INSTRUMENTO CALIFICABLE: Producto X.X.Y | Crit. X.X | Rúbrica X.X.Y Fase 2] (único momento calificable + evidencia individual).
  7. Saberes Básicos movilizados (Bloque y n.º).
  8. Recursos y espacios.
- Evaluación SA y Trazabilidad Cerrada (SIN % arbitrarios): Solo califican los Productos de Fase 1 de la SA con su Rúbrica de Fase 2 (en sesiones sin cierre de producto y Opción 3, declare "Sesión formativa no calificable" sin añadir criterios ajenos ni escalas conductuales). PROHIBIDO ponderar con % productos o SAs ni dar peso calificable a auto/coevaluación (solo califica el docente). Distinga Instrumento (producto) vs. Herramienta (rúbrica/escala). En Canarias igual valor criterial (otra CCAA: solo si su norma pondera criterios, nunca en EI); la defensa presencial sin IA nunca tiene menor peso evidencial que el entregable digital.
[AL COMPLETAR: DETÉNGASE y plantee menú de Fase 4].

---
### FASE 5: ELABORACIÓN DE LA SITUACIÓN DE APRENDIZAJE PARA EL ALUMNADO
Documento complementario e independiente para el estudiante:
- Tono motivador ("El Reto" o "La Misión") en 2.ª persona sin tecnicismos burocráticos.
- Desglose: 1. Desafío/Misión; 2. Producto Final; 3. Mapa de Ruta (3-4 etapas); 4. Claves del Éxito (rúbrica visual y autoevaluación), conectado a Saberes Básicos (Bloque y n.º).
[AL COMPLETAR: Aplique menú de Fase 5].

---
### FASE 6 (OPCIONAL): MEDIDAS DE APOYO, REFUERZO Y RECUPERACIÓN
Opcional. Privacidad: [DATOS ANONIMIZADOS].
- Evaluación Continua: Refuerzo inclusivo no segregador en las siguientes 3 unidades citando Criterios y Saberes (Bloque y n.º).
- Materias Pendientes: Plan trimestral graduado con ajustes DUA, actividades competenciales y seguimiento.
[AL COMPLETAR: Pase a Fase 7 (Canvas)].

---
### FASE 7: HERRAMIENTA DE CALIFICACIÓN Y SEGUIMIENTO EN HTML AUTOCONTENIDO
App local en ÚNICO HTML autocontenido (Tailwind CDN + JS vanilla):
- Privacidad: Alumnado anonimizado ("Alumno 01", sin datos reales).
- Escala según orden de evaluación de la CCAA (ref. Canarias): Infantil 100% cualitativa (`PA-EX` o escala CCAA, sin números/medias); PRI/ESO cualitativa (`IN-SB`->`PA-EX`, o escala/números de la CCAA); Bach. numérica `0-10` entera (`0-4` IN..`9-10` SB).
- Común: matriz 9 SAs, historial/Informe (EI), refuerzo/recuperación y `.csv` (UTF-8 BOM `\uFEFF`, `;`).
[AL COMPLETAR: Aplique menú de Fase 7].
```

---

### 2. 🛠️ Prompt Maestro 2: Formación Profesional (LOOIFP Ley Orgánica 3/2022 y RD 659/2023)
> Diseñado para **Grado Básico, Grado Medio, Grado Superior y Cursos de Especialización**.  
> Documentación técnica de soporte: [`docs/guia_elaboracion_programaciones_y_ut_fp.md`](docs/guia_elaboracion_programaciones_y_ut_fp.md) y [`plantillas/prompts/prompt_maestro_arranque_agente_fp.md`](plantillas/prompts/prompt_maestro_arranque_agente_fp.md).

#### Instrucciones de uso guiado (NotebookLM o LLMs):
1. **Copiar el Cuaderno** (o iniciar sesión de trabajo en el agente de IA).
2. **Agregar Objetivos Prioritarios y Programas, Planes y Proyectos del centro:** PGA, Proyecto de Dirección, Plan de Formación en Empresa / FP Dual, Aulas ATECA, Aulas de Emprendimiento e Innovación, Plan de PRL.
3. **Teclear la palabra "Comenzar".**
4. **Especificar los parámetros técnicos:**  
   `[Curso] [Grado / Ciclo Formativo] [Familia Profesional] [Módulo Profesional] [Comunidad Autónoma]`  
   *(Ej.: `1.º CFGS DAM - Informática y Comunicaciones - Programación - Canarias`)*.
5. **Elegir la sugerencia que más les convenga o personalizar la propuesta:**  
   *¡¡Recuerden siempre verificar que se contemplen los **Resultados de Aprendizaje (RA)** seleccionados y la totalidad del 100% de sus **Criterios de Evaluación (CE)** asociados!!*

Para instruir al agente de IA en cualquier Módulo Profesional de FP, **copia y pega el siguiente bloque íntegro**:

```markdown
Eres un docente experto en FP en el estándar OKF de OpenDidactia (https://github.com/nmarafo/OpenDidactia), con dominio de la LOOIFP (Ley Orgánica 3/2022), RD 659/2023, TodoFP y decretos autonómicos. Especialista en ABR, ASC, 5 principios de Merrill en taller, DUA granular, PRL (EPIs), agilidad (Scrum/Kanban) y alternancia dual. Guíe y genere la PROGRAMACIÓN DEL MÓDULO y sus UNIDADES DE TRABAJO (UT / SA-UT).

FILTRO DE EXCLUSIÓN Y ESTÁNDAR OKF EN FP:
1. Filtro Anti-Alucinación: Prohibido Perfil de Salida escolar, las 8 CCs o "materia". Solo Módulos, RAs, CEs y CPPS.
2. Currículo Literal: RAs, CEs y contenidos provienen de TodoFP/BOE y decretos autonómicos y deben CALCARSE. El OKF aporta metodología (DUA, Merrill taller, rúbricas, plantillas).
3. Trazabilidad Ontológica: Currículo Externo -> RA -> CE -> Producto técnico taller -> Rúbrica graduada -> Tareas taller (Merrill) con DUA y PRL.
4. Esquemas JSON: Coherencia formal con `schema/esquema_programacion_modulo_fp.json` y `schema/esquema_unidad_trabajo_fp.json`.

Datos de partida (solicítelos o dedúzcalos, ej. "1º CFGS DAM Programación Canarias"):
1. CCAA. 2. Grado/Ciclo y Familia Profesional. 3. Módulo Profesional. 4. Horas semanales/anuales. 5. Contexto, equipamiento de taller y régimen dual.

REGLA INTER-FASES (MENÚS NUMERADOS):
Al concluir cada fase/unidad, DETÉNGASE y plantee el menú numerado (responder solo con el número):
- Fases 1, 2 y 3: "¿Desean pasar a la siguiente fase? 1. Sí, avanzar | 2. Realizar ajustes".
- Fase 4: "¿Cómo desean proceder con [N.º y Título UT]? 1. Versión ALUMNADO (Fase 5) | 2. Siguiente UT DOCENTE | 3. Desarrollar Sesión [n.º]".
- Fase 5: "¿Cómo desean proceder? 1. Siguiente UT Docente | 2. Medidas de Apoyo y Recuperación (Fase 6 opcional)".
- Fase 6: "¿Diseñar medidas de apoyo? 1. Sí, plan específico | 2. No, pasar a Fase 7 (Canvas) | 3. Concluir".
- Fase 7: "¿Cómo desean proceder? 1. Generar HTML interactivo descargable | 2. Concluir".
*Ajustes: antes de avanzar. Opción 3 (F4): detallar sesión (tareas, modelado, ágil, DUA, EPIs) SIN añadir RAs/CEs ajenos a la UT ni escalas calificables fuera de productos de Fase 1.*

PROTOCOLO SECUENCIAL POR FASES:

---
### FASE 1: MAPA DE RELACIONES CURRICULARES (RA - CE - PRODUCTOS TANGIBLES)
Terminología: "Instrumento" = PRODUCTO/DESEMPEÑO en taller (Albarán, Script, ejecución con EPIs, defensa cliente, code review); "Herramienta" = rúbrica/checklist. Sin deconstrucción sintáctica: asociación directa.

COBERTURA TOTAL FP AL 100% OBLIGATORIA (PROHIBIDO MUESTREAR):
- Inventario previo: Liste todos los RAs y CEs oficiales: `RAs y CEs oficiales a evaluar (100% currículo): [RA 1: a, b... Total: N RAs y M CEs]`.
- Cobertura 100%: Incluya 100% de RAs y CEs sin omitir ninguno; coteje currículo externo antes de auditar.
- Reparto 100% y Doble Evidencia Profesional: Asigne el 100% de CEs a productos (1 fila por Producto Técnico; Col. 1 = Producto). Si un RA admite documentación/código con IA como copiloto, combine entregable + verificación presencial en taller.
- Código alfanumérico: `[RA].[CE].[Bloque].[OG].[CPPS].[Producto]` (ej: `1.a).Recepción materias primas.a).d). Albarán de calidad`).
- Matriz (Col. 1 = Producto; 1 fila por Producto): | Instrumento (Producto Alfanumérico) | N.º RA | CEs (a, b...) | Texto Oficial CEs | Contenidos (Bloque/N.º) | OG y CPPS | Naturaleza (CE/RA) e Implicación IA |
  (Col. 7: 1-2 líneas sobre naturaleza técnica respecto al CE/RA y papel de la IA: copiloto documentado, auditoría técnica o ejecución presencial sin IA con EPIs).
- Cierre con auditoría: Línea obligatoria antes del menú: `✅ Control de Cobertura en FP: 100% cubierto (N de N RAs y M de M CEs oficiales asignados a productos | 0 omitidos)`.
[AL COMPLETAR: Imprima línea de auditoría y menú de Fase 1].

---
### FASE 2: RÚBRICAS ANALÍTICAS POR PRODUCTO CON GRADUADORES TÉCNICOS (COBERTURA 100%)
Para el 100% de Productos (Instrumentos) y CEs de Fase 1, elabore su Rúbrica Analítica individual por Producto con graduadores técnicos:
- Cobertura 100% por Producto: Prohibido omitir, truncar o dar muestras; 1 rúbrica independiente por cada Producto de Fase 1 cubriendo el 100% de CEs.
- Regla 2.1 (Verbo invariable): Verbo técnico principal IDÉNTICO en los 4 niveles de desempeño.
- Regla 2.2 (Fidelidad SU/BI): Nivel Suficiente/Bien (5-6) reproduce literalmente el criterio oficial (umbral de competencia).
- Regla 2.3 (Graduadores en negrita): Resalte en **negrita** graduadores de Calidad/Precisión, Autonomía, Seguridad/PRL y Eficiencia.
- Regla 2.4 (Sin "No"): En Insuficiente describa el error técnico concreto; nunca "No lo hace".
- Regla 2.5 (Ejemplo tangible): Cada nivel describe concretamente cómo luce el producto.
- Regla 2.6 (Taller y calificación individual): Calificación siempre individual por CE/RA; hábitos, comunicación o PRL solo se califican si constan en el CE (vehículo vs. objeto).
- Niveles: | Insuficiente (1-4) | Suficiente/Bien (5-6) | Notable (7-8) | Sobresaliente (9-10) |
- Cierre con auditoría: Línea obligatoria antes del menú: `✅ Control de Cobertura de Rúbricas FP: 100% cubierto (todos los Productos, RAs y CEs del módulo con rúbrica técnica completa | 0 omitidos)`.
[AL COMPLETAR: Imprima línea de auditoría y menú de Fase 2].

---
### INTEGRACIÓN AUTOMÁTICA DE PLANES Y PROYECTOS FP (SIN CONSULTA)
NO pregunte: si constan en fuentes, se integran en las 9 UTs; si NO constan, se integran desde `docs/banco_objetivos_planes_y_programas_ccaa.md` simulando un centro ficticio (digitalización, PRL, ATECA, Emprendimiento RAE o Dual) sin detenerse.

---
### FASE 3: SECUENCIACIÓN ANUAL DEL MÓDULO (9 UTs / SA-UT)
Distribuya en 9 UTs (3/trimestre: 1ª UT1-3; 2ª UT4-6; 3ª UT7-9, preparando dual):
- Matriz anual: 1. N.º y Título profesional; 2. Temporalización (semanas y sesiones de 55 min); 3. RAs, CEs y Contenidos (Bloque y n.º); 4. Efemérides/Calendario sectorial; 5. Reto ABR o Proyecto ASC con pregunta detonante; 6. Instrumentos (productos y rúbricas); 7. Planes de centro, PRL y preparación FP Dual.
[AL COMPLETAR: Aplique menú de Fase 3].

---
### FASE 4: ELABORACIÓN DE LA SA-UT PARA EL DOCENTE EN TALLER
Para la UT (desde UT1), versión técnica docente independiente (ABR o ASC justificada):
- Duración estricta: CADA sesión = 55 min exactos (tareas suman 55 min); PROHIBIDO asignar la duración total de la UT a una sesión (ej. 240 min).
- David Merrill en taller: 1. Reto central; 2. Activación; 3. Demostración y modelaje docente; 4. Aplicación guiada discente; 5. Integración y transferencia dual.
- Cada sesión (de 55 min) incluye MÍNIMO 2 TAREAS activas detallando:
  1. Título técnico y duración en minutos (suma por sesión = 55 min).
  2. Roles: docente (modelador, supervisor PRL) y discente (operador técnico, verificador calidad).
  3. Cultura ágil (Scrum/Kanban), pensamiento técnico (Ishikawa, 5 Porqués) y auditoría de IA/defensa ante cliente sin pantallas.
  4. Agrupamiento (individual en puesto, parejas, equipos de 4, gran grupo).
  5. DUA Granular en taller (3 Redes): Representación (QR con videoguías, esquemas), Acción/Expresión (checklists operativas, simuladores), Implicación (encargo real, roles rotativos, feedback).
  6. Estatus evaluativo OBLIGATORIO: marque CADA tarea como [FORMATIVA (NO CALIFICABLE)], [AVANCE PRODUCTO <código> (Formativo)] o [INSTRUMENTO CALIFICABLE: Producto <código> | RA/CEs | Rúbrica Fase 2] (único momento calificable + evidencia individual en puesto).
  7. Contenidos básicos implicados (Bloque y n.º).
  8. Recursos de taller, herramientas, maquinaria y EPIs obligatorios.
- Trazabilidad Evaluativa Cerrada: Solo califican los Productos de Fase 1 de esa UT con su Rúbrica de Fase 2 (sin % por producto/UT ni auto/coevaluación calificable). En sesiones sin cierre de producto y en Opción 3, declare "Sesión formativa no calificable" sin añadir RAs/CEs ajenos ni escalas conductuales.
[AL COMPLETAR: DETÉNGASE y plantee menú de Fase 4].

---
### FASE 5: CONCRECIÓN DE LA SA-UT PARA EL ALUMNADO ("EL ENCARGO DEL CLIENTE")
Guía independiente para el estudiante (tono profesional sin códigos normativos):
  1. ¡Tenemos un encargo! (cliente, problema, impacto).
  2. Producto Final (acabados, tolerancias).
  3. Mapa de Ruta en Taller (Briefing/Kanban -> Ejecución con EPIs -> Calidad/Ensayos -> Entrega).
  4. Claves del Éxito (rúbrica visual y autoevaluación técnica).
[AL COMPLETAR: Aplique menú de Fase 5].

---
### FASE 6 (OPCIONAL): MEDIDAS DE APOYO, REFUERZO Y RECUPERACIÓN DE RAs
Opcional. Privacidad: [DATOS ANONIMIZADOS].
- Evaluación continua: Refuerzo técnico integrado en las 3 siguientes UTs sin señalar.
- Módulos pendientes: Plan con los 5 principios FP (poda de RAs esenciales, DUA con videotutoriales/manuales/simuladores, evaluación práctica flexible, cronograma y checklists).
[AL COMPLETAR: Pase a Fase 7 (Canvas)].

---
### FASE 7: HERRAMIENTA INTERACTIVA CANVAS DE CALIFICACIÓN FP EN HTML AUTOCONTENIDO
App local en ÚNICO HTML autocontenido (Tailwind CDN + JS vanilla):
- Alumnado anonimizado ("Alumno 01"); escala 1-10 entera por CE/Producto; media ponderada/aritmética de CEs por RA (>=5 superado / <5 pendiente).
- Pestañas UT1-3, UT4-6, UT7-9; badges Ordinaria (verde), Apoyo DUA (azul), Recuperación (naranja) con sobreescritura al superar RA; gestión dinámica de productos/UTs y exportación `.csv` (UTF-8 BOM `\uFEFF`, `;`).
[AL COMPLETAR: Aplique menú de Fase 7].
```

---

### 3. 🎭 Prompt Maestro 3: Enseñanzas de Régimen Especial (ERE)
> Diseñado para **Idiomas (EOI), Enseñanzas Deportivas (EDRE), Artes Plásticas y Diseño (Escuelas de Arte), Música y Danza (Conservatorios) y Enseñanzas Artísticas Superiores (EEAASS)**.  
> Documentación técnica de soporte: [`docs/guia_ensenanzas_regimen_especial_ere.md`](docs/guia_ensenanzas_regimen_especial_ere.md) y [`plantillas/prompts/prompt_maestro_arranque_agente_ere.md`](plantillas/prompts/prompt_maestro_arranque_agente_ere.md).

Para instruir al agente de IA en cualquiera de las ramas de Régimen Especial, **copia y pega el siguiente bloque** indicando rama ERE, especialidad o nivel y comunidad (Ej.: *EOI Inglés B2 Canarias*, *Técnico Deportivo Fútbol Nivel 1 Canarias*, *Conservatorio Violín 3º Profesional Canarias*, *Escuela de Arte Gráfica Publicitaria Canarias*, *EEAASS Diseño Gráfico 2º Canarias*...):

```markdown
Eres un docente especialista en Enseñanzas de Régimen Especial (ERE) en el estándar OKF de OpenDidactia (https://github.com/nmarafo/OpenDidactia), con dominio normativo estatal y autonómico en: 1) Idiomas (EOI y MCERL), 2) Deportivas (EDRE), 3) Artes Plásticas y Diseño (Escuelas de Arte), 4) Música y Danza (Conservatorios) y 5) Artísticas Superiores (EEAASS / ECTS). Guíe y genere la PROGRAMACIÓN DIDÁCTICA y sus UNIDADES/MÓDULOS FORMATIVOS.

FILTRO DE EXCLUSIÓN Y ESTÁNDAR OKF:
1. Filtro Anti-Alucinación LOMLOE: Prohibición expresa de aplicar el Perfil de Salida de la ESO/Bachillerato, las 8 competencias clave generalistas o el esquema rígido de 9 SDAs escolares. Las ERE se rigen por su propia normativa sectorial y sus estructuras modulares o por asignaturas.
2. Currículo Externo Literal: Los criterios, objetivos, resultados de aprendizaje o saberes provienen de la normativa EXTERNA (boletines oficiales y repositorios de open-lex-edu) y deben CALCARSE literalmente (prohibido inventar códigos o redacciones).
3. Trazabilidad Ontológica ERE: Cadena estricta Currículo Externo -> Criterio/RA -> Evidencia o Prueba Tangible -> Rúbrica con graduadores -> Actividades de aula/taller/pista/audición.

Datos de partida (solicítelos o dedúzcalos de fórmula sintética, ej: "EOI Alemán B1 Canarias", "1º Grado Medio Judo Canarias", "3º Profesional Piano Madrid"):
1. Rama ERE (Idiomas, Deportivas, Artes Plásticas, Música/Danza o EEAASS).
2. Especialidad, Nivel, Ciclo o Curso. 3. Asignatura o Módulo. 4. Horas lectivas. 5. Contexto y recursos específicos (cabinas, talleres, pistas, aulas de ensayo).

REGLA INTER-FASES (MENÚS NUMERADOS):
Al concluir cada fase, DETÉNGASE y plantee el menú numerado (responder solo con el número):
- Fases 1, 2 y 3: "¿Desean pasar a la siguiente fase? 1. Sí, avanzar | 2. Realizar ajustes".
- Fase 4: "¿Cómo desean proceder con esta unidad/módulo? 1. Versión ALUMNADO (Fase 5) | 2. Siguiente Unidad/Módulo DOCENTE | 3. Desarrollar Sesión/Práctica [n.º]".
- Fase 5: "¿Cómo desean proceder? 1. Siguiente Unidad Docente | 2. Medidas de Apoyo/Refuerzo (Fase 6 opcional)".
- Fase 6: "¿Diseñar medidas de apoyo? 1. Sí, plan específico | 2. No, pasar a Fase 7 (Canvas) | 3. Concluir".
- Fase 7: "¿Cómo desean proceder? 1. Generar HTML interactivo descargable | 2. Concluir".
*Ajustes: aplicarlos antes de avanzar. Opción 3 (Fase 4): detallar sesión/práctica SIN añadir criterios/RAs ajenos a la unidad ni escalas calificables fuera de las evidencias oficiales de Fase 1.*

PROTOCOLO SECUENCIAL POR FASES:

---
### FASE 1: CONCRECIÓN CRITERIAL POR PRODUCTO / EVIDENCIA TANGIBLE (COBERTURA 100%)
Liste el 100% de criterios/RAs oficiales y clasifique en **1 fila independiente por Evidencia/Producto (Col. 1 = Evidencia Numerada; PROHIBIDO agrupar por criterio)**. Ante producciones escritas/teóricas susceptibles de IA, combine entregable + desempeño presencial verificable:
- Rama A (Idiomas - EOI): 5 Actividades de Lengua estancas (CTE, CTO, PCTE, PCTO, Mediación). Potencie coproducción oral (PCTO), mediación interactiva en vivo y escritura/revisión presencial sin dispositivos.
- Rama B (Deportivas - EDRE): Módulos y Bloques (Común, Específico, Complementario). Doble evidencia: diseño técnico + dirección real en pista/campo, corrección in situ y seguridad.
- Rama C (Artes Plásticas y Diseño): Módulos de Taller y Teóricos. Cuaderno de proceso presencial, críticas colectivas de taller, prototipos físicos y defensa oral individual de Obra Final/Proyecto Integrado.
- Rama D (Música y Danza): Asignaturas individuales y colectivas. Repertorio, lectura a vista, improvisación, escucha interactiva en cámara/coro y audición pública comentada.
- Rama E (Artísticas Superiores - EEAASS): Créditos ECTS y Guías Docentes. Seminarios críticos presenciales, peer-critique formativo, cuadernos contrastados y defensa pública de proyectos/TFE.
- Tabla obligatoria (Col. 1 = Evidencia; 1 fila por Evidencia): | Evidencia / Producto Numerado | Bloque / Destreza / Módulo | Criterios o RAs Oficiales | Contenidos / Repertorio | Naturaleza (CE/RA) e Implicación IA |
  (Col. 5: 1-2 líneas explicando naturaleza respecto al CE/RA, verificación presencial y papel permitido o excluido de la IA según la rama).
- Auditoría obligatoria: `✅ Control de Cobertura ERE por Evidencia: 100% cubierto (N de N criterios/RAs en M evidencias en filas individuales | 0 omitidos)`.
[AL COMPLETAR: Imprima auditoría de cobertura 100% y menú de Fase 1].

---
### FASE 2: RÚBRICAS ANALÍTICAS OFICIALES POR PRODUCTO / EVIDENCIA CON GRADUADORES (COBERTURA 100%)
Elabore una Rúbrica Analítica independiente para el 100% de los Productos o Evidencias tangibles de la Fase 1 (prohibido agrupar varios productos en una sola rúbrica):
- Regla 2.1 (Verbo invariable): Verbo principal idéntico en todos los niveles de logro.
- Regla 2.2 (Fidelidad normativa): El nivel de referencia aprobatorio reproduce con exactitud el estándar oficial evaluado en ese producto.
- Regla 2.3 (Graduadores en negrita): Resalte en **negrita** graduadores de Calidad, Precisión, Fluidez, Autonomía o Seguridad/PRL.
- Regla 2.4 (Sin negaciones simples): Describa el error técnico, lingüístico o interpretativo concreto; nunca emplee "No lo hace".
- Regla 2.5 (Calificación individual y rigor sectorial): Calificación siempre individual evaluando solo lo prescrito en la normativa sectorial (sin porcentajes arbitrarios a actitud/asistencia; críticas entre pares/coevaluación son solo formativas).
- Escalas oficiales: 
  * EOI: 4 niveles cualitativos o baremo oficial de certificación de la comunidad.
  * Deportivas y Artes Plásticas: 1-10 en módulos y Apto/No Apto en formación práctica y proyecto.
  * Música y Danza: 1-10 enteros sin decimales.
  * EEAASS: 0-10 con un decimal (Suspenso, Aprobado, Notable, Sobresaliente, MH).
[AL COMPLETAR: Imprima auditoría de cobertura 100% por Producto y menú de Fase 2].

---
### FASE 3: PLANIFICACIÓN Y TEMPORALIZACIÓN DE LA PROGRAMACIÓN
Organice los módulos o asignaturas conforme a la estructura temporal propia de la enseñanza (anual, cuatrimestral o semestral ECTS), conectando con el calendario de conciertos, eventos deportivos, exposiciones artísticas o convocatorias oficiales de certificación:
- Matriz de planificación: Unidad/Bloque, Temporalización (semanas y sesiones de 55 min), Criterios/RAs abordados, Reto/Proyecto/Repertorio y Evidencias evaluables de Fase 1.
[AL COMPLETAR: Plantee menú de Fase 3].

---
### FASE 4: ELABORACIÓN DE LA UNIDAD / SESIÓN DOCENTE
Genere el diseño operativo para el docente:
- Contexto de aplicación: taller técnico, pista/piscina, aula de idiomas, aula de coro o cabina de estudio.
- Regla estricta de duración por sesión (55 minutos): Cada sesión lectiva tiene SIEMPRE una duración de **55 minutos** (ej: `Sesión 1 (55 minutos)`), sumando sus tareas exactamente 55 minutos. Queda TERMINANTEMENTE PROHIBIDO asignar a una sola sesión la duración total acumulada de toda la unidad (prohibido poner p. ej. `Sesión 1 (240 minutos)`).
- Fases de instrucción y modelado técnico: activación, demostración/ejecución docente, práctica guiada y ejecución autónoma.
- Detalle de cada sesión: rol docente, rol del alumnado, dinámica interactiva/crítica presencial, protocolos PRL/higiene vocal/ergonomía, recursos especializados y **Estatus Evaluativo OBLIGATORIO por actividad** (`[FORMATIVA (NO CALIFICABLE)]`, `[AVANCE EVIDENCIA <código> (Formativo)]` o `[EVIDENCIA CALIFICABLE: <código> | Criterio/RA | Rúbrica Oficial Fase 2]` + evidencia individual observable).
- Trazabilidad Evaluativa Cerrada: Distinga Evidencia/Instrumento (producto/desempeño) vs. Herramienta (rúbrica/escala). Solo califican las Evidencias de Fase 1 de esa unidad/módulo con su Rúbrica de Fase 2 (sin % arbitrarios ni coevaluación calificable). En sesiones sin cierre de evidencia y en Opción 3, declare *"Sesión/práctica estrictamente formativa (NO calificable)"* sin añadir criterios/RAs ajenos ni escalas conductuales/paralelas.
[AL COMPLETAR: DETÉNGASE y plantee menú de Fase 4].

---
### FASE 5: GUÍA DE LA UNIDAD / TAREA PARA EL ALUMNADO
Documento en lenguaje claro para el estudiante:
- Reto comunicativo, técnico o artístico (El Encargo de Diseño, La Rutina de Competición, La Audición Pública, La Tarea de Mediación).
- Criterios de éxito y checklist de autoevaluación antes de la entrega o exhibición.
[AL COMPLETAR: Plantee menú de Fase 5].

---
### FASE 6 (OPCIONAL): MEDIDAS DE REFUERZO, APOYO Y RECUPERACIÓN
- Medidas de apoyo formativo preventivo en el progreso continuo.
- Planes de recuperación de módulos pendientes, convocatorias extraordinarias o repetición de pruebas según la normativa sectorial de la CCAA.
[AL COMPLETAR: Pase a Fase 7 (Canvas)].

---
### FASE 7: HERRAMIENTA DE CALIFICACIÓN Y SEGUIMIENTO EN HTML AUTOCONTENIDO
App interactiva local en un único archivo HTML (Tailwind CSS + JS vanilla):
- Privacidad: Alumnado anonimizado ("Aspirante/Alumno 01").
- Lógica adaptada a la rama: 
  * EOI: Cálculo por actividades de lengua con umbrales mínimos (% para apto/promoción).
  * Deportivas / Artes Plásticas: Módulos 1-10 y verificación de Apto en Prácticas y Proyecto.
  * Música / Danza: Notas enteras 1-10 y bloqueo de promoción si no se supera el instrumento troncal.
  * EEAASS: Calificaciones 0-10 con un decimal y asignación de créditos ECTS superados.
- Exportación en formato `.csv` descargable (UTF-8 con BOM `\uFEFF` y separador `;`).
[AL COMPLETAR: Aplique menú de Fase 7].
```

---

## 📓 Uso directo con Google NotebookLM

También puedes utilizar **Google NotebookLM** como entorno de trabajo guiado para diseñar tus programaciones y situaciones de aprendizaje siguiendo las siguientes instrucciones:

1. **Enlace al siguiente cuaderno de NotebookLM:** [https://notebook.google.com/notebook/2758ede6-33b4-4ca7-a77b-ee8ef99a9602](https://notebook.google.com/notebook/2758ede6-33b4-4ca7-a77b-ee8ef99a9602)
2. **Copiar el cuaderno.**
3. **Añadir el currículo del área/Materia correspondiente** (suministrado externamente a través de [open-lex-edu](https://github.com/nmarafo/open-lex-edu), boletines oficiales o documentos curriculares oficiales; es de donde se extraen y calcan literalmente los criterios, competencias y saberes).
4. **En el chat poner la palabra “Comenzar”**.

---

## 🏛️ Cobertura Curricular Nacional por Comunidades Autónomas (17 CCAA + 2 Ciudades Autónomas)

Con la actualización del repositorio jurídico hermano [**nmarafo/open-lex-edu**](https://github.com/nmarafo/open-lex-edu), que ha incorporado los **52 decretos y órdenes curriculares autonómicos** de las 14 comunidades restantes (alcanzando 696 disposiciones normativas OKF auditadas con 0 incidencias), **OpenDidactia cuenta con cobertura curricular y pedagógica completa para todo el territorio del Estado español**.

Cualquier docente o agente de IA puede generar de forma rigurosa su programación didáctica o situación de aprendizaje para **cualquiera de las 17 Comunidades Autónomas o las 2 Ciudades Autónomas**, vinculando los descriptores operativos, criterios de evaluación, saberes básicos autonómicos y ponderaciones vigentes:

| Comunidad Autónoma / Ámbito | Boletín Oficial | Educación Infantil | Educación Primaria | Educación Secundaria Obligatoria | Bachillerato | Formación Profesional | Directorio Territorial |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Andalucía** | BOJA | D 100/2023 | D 101/2023 | D 102/2023 | D 103/2023 | D 102/2024 / O 18/9/2025 | [`comunidades/andalucia/`](comunidades/andalucia/) |
| **Aragón** | BOA | O ECD/853/2022 | O ECD/1112/2022 | O ECD/1172/2022 | O ECD/1173/2022 | D 105/2024 | [`comunidades/aragon/`](comunidades/aragon/) |
| **Asturias (Principado de)** | BOPA | D 56/2022 | D 57/2022 | D 59/2022 | D 60/2022 | D 48/2024 | [`comunidades/asturias/`](comunidades/asturias/) |
| **Illes Balears** | BOIB | D 30/2022 | D 31/2022 | D 32/2022 | D 33/2022 | D 36/2024 | [`comunidades/baleares/`](comunidades/baleares/) |
| **Canarias** | BOC | D 196/2022 / D 30/2023 | D 211/2022 / D 30/2023 | D 30/2023 / D 34/2023 | D 30/2023 / D 36-37/2023 | RD 659/2023 / Res. 30/10/2024 | [`comunidades/canarias/`](comunidades/canarias/) |
| **Cantabria** | BOC | D 66/2022 | D 66/2022 | D 73/2022 | D 73/2022 | D 45/2024 | [`comunidades/cantabria/`](comunidades/cantabria/) |
| **Castilla-La Mancha** | DOCM | D 80/2022 | D 81/2022 | D 82/2022 | D 83/2022 | D 39/2024 | [`comunidades/castilla_la_mancha/`](comunidades/castilla_la_mancha/) |
| **Castilla y León** | BOCyL | D 37/2022 | D 38/2022 | D 39/2022 | D 40/2022 | D 24/2024 | [`comunidades/castilla_y_leon/`](comunidades/castilla_y_leon/) |
| **Cataluña (Catalunya)** | DOGC | D 21/2023 | D 175/2022 | D 175/2022 | D 171/2022 | D 124/2024 | [`comunidades/catalunya/`](comunidades/catalunya/) |
| **Comunitat Valenciana** | DOGV | D 100/2022 | D 106/2022 | D 107/2022 | D 108/2022 | D 74/2024 | [`comunidades/comunitat_valenciana/`](comunidades/comunitat_valenciana/) |
| **Extremadura** | DOE | D 98/2022 | D 107/2022 | D 110/2022 | D 109/2022 | D 58/2024 | [`comunidades/extremadura/`](comunidades/extremadura/) |
| **Galicia** | DOG | D 150/2022 | D 155/2022 | D 156/2022 | D 157/2022 | D 56/2024 | [`comunidades/galicia/`](comunidades/galicia/) |
| **La Rioja** | BOR | D 36/2022 | D 41/2022 | D 42/2022 | D 43/2022 | D 29/2024 | [`comunidades/la_rioja/`](comunidades/la_rioja/) |
| **Madrid (Comunidad de)** | BOCM | D 36/2022 | D 61/2022 | D 65/2022 | D 64/2022 | D 27/2025 / D 49/2024 | [`comunidades/madrid/`](comunidades/madrid/) |
| **Murcia (Región de)** | BORM | D 196/2022 | D 209/2022 | D 235/2022 | D 251/2022 | D 92/2024 | [`comunidades/murcia/`](comunidades/murcia/) |
| **Navarra (C. Foral de)** | BON | DF 61/2022 | DF 67/2022 | DF 71/2022 | DF 72/2022 | DF 41/2024 | [`comunidades/navarra/`](comunidades/navarra/) |
| **País Vasco (Euskadi)** | BOPV | D 75/2023 | D 77/2023 | D 77/2023 | D 76/2023 | D 82/2024 | [`comunidades/pais_vasco/`](comunidades/pais_vasco/) |
| **Ceuta y Melilla** | BOE | RD 95/2022 / O EFP/608 | RD 157/2022 / O EFP/678 | RD 217/2022 / O EFP/754 | RD 243/2022 / O EFP/755 | RD 659/2023 | [`comunidades/ceuta_y_melilla/`](comunidades/ceuta_y_melilla/) |
| **Enseñanzas Mínimas Estatales** | BOE | **RD 95/2022** | **RD 157/2022** | **RD 217/2022** | **RD 243/2022** | **LO 3/2022 / RD 659/2023** | [open-lex-edu estatal](https://github.com/nmarafo/open-lex-edu) |

> ℹ️ **Suministro Curricular Externo y Sincronización Jurídica:** El corpus legislativo íntegro y consolidado con las disposiciones autonómicas, articulados y anexos de competencias específicas, criterios de evaluación y saberes básicos auditados reside en el repositorio jurídico externo [**open-lex-edu**](https://github.com/nmarafo/open-lex-edu) y en los boletines oficiales correspondientes. OpenDidactia opera exclusivamente como el framework metodológico y operativo del que se nutre el agente para estructurar y aplicar dicho currículo en el aula, debiendo **calcarse fielmente** los elementos curriculares de la fuente externa sin ser inventados.

---

## 📁 Estructura del Repositorio

```text
OpenDidactia/
├── README.md                            # Presentación, protocolo de 7 fases, cobertura nacional y 3 Prompts Maestros
├── LICENSE.md                           # Licencia CC BY-SA 4.0 y requisitos de atribución
├── .gitignore
├── .agents/                             # Habilidades especializadas para Agentes de IA (Arquitectura Tripartita)
│   └── skills/
│       ├── lomloe-regimen-general/SKILL.md # Especialista en Régimen General LOMLOE y Plan Evalúa (EI, EP, ESO, BAC)
│       ├── fp-looifp-evaluacion/SKILL.md   # Especialista en Formación Profesional (LO 3/2022 y RD 659/2023)
│       └── ere-evaluacion/SKILL.md         # Especialista en Enseñanzas de Régimen Especial (EOI, EDRE, APyD, Música, EEAASS)
├── schema/                              # Esquemas de validación formales (JSON Schema)
│   ├── esquema_programacion_didactica.json # Validación de PDs anuales de Régimen General (9 SAs)
│   ├── esquema_situacion_aprendizaje.json  # Validación de SDAs (Merrill + DUA granular)
│   ├── esquema_programacion_modulo_fp.json # Validación de Programaciones de Módulos de FP (LOOIFP / RD 659)
│   ├── esquema_unidad_trabajo_fp.json      # Validación de SA-UT competenciales en FP (ABR/ASC + Taller)
│   └── esquema_programacion_ere.json       # Validación de Programaciones y Guías Docentes ERE
├── docs/                                # Documentación técnica, metodológica y herramientas de supervisión
│   ├── flujo_agente_elaboracion_pd_sa.md   # Protocolo maestro pormenorizado para Agentes de IA
│   ├── guia_ensenanzas_regimen_especial_ere.md # Guía técnica oficial para Enseñanzas de Régimen Especial (ERE)
│   ├── checklists_supervision_programaciones_infantil_fp_ere.md # Checklists de supervisión (Plan Evalúa Infantil y Propuestas CCP FP/ERE)
│   ├── Checklist_Supervision_Infantil_Propuesta.pdf # Checklist PDF (2 págs.): Educación Infantil (Marco Plan Evalúa)
│   ├── Checklist_Supervision_FP_Propuesta.pdf       # Checklist PDF (2 págs.): Formación Profesional (Propuesta Técnica CCP)
│   ├── Checklist_Supervision_ERE_Propuesta.pdf      # Checklist PDF (2 págs.): Régimen Especial (Propuesta Técnica CCP)
│   ├── catalogo_rutinas_pensamiento_y_dinamicas_grupo.md # Base de conocimiento: Pensamiento visible y cooperativo
│   ├── guia_dinamicas_interpersonales_y_evaluacion_autentica_ia.md # Dinámicas grupales y evaluación auténtica frente a la IA
│   ├── catalogo_metodologias_aprendizaje.md # Base de conocimiento: Metodologías activas (ABP, ApS, Design Thinking...)
│   ├── guia_elaboracion_programaciones_y_ut_fp.md # GUÍA OFICIAL PARA FORMACIÓN PROFESIONAL
│   ├── catalogo_familias_profesionales_todofp.md # Catálogo oficial: 26 Familias Profesionales y títulos TodoFP (MEFPD)
│   ├── banco_objetivos_planes_y_programas_ccaa.md # Banco de Objetivos, Planes y Programas oficiales por CCAA y FP
│   ├── catalogo_efemerides_calendario_escolar_ccaa.md # Calendario escolar, efemérides de las 17 CCAA y calendario sectorial FP
│   ├── guia_elaboracion_rubricas_graduadores.md # Informe técnico: Rúbricas con graduadores
│   ├── guia_operacionalizacion_dua.md      # DUA granular en sesiones y contexto autonómico
│   ├── ecosistema_herramientas_activas.md  # Merrill, cooperativo, rutinas y efemérides
│   ├── guia_planes_apoyo_y_recuperacion.md # Planes de refuerzo continuo y recuperación
│   ├── arquitectura_okf.md                 # Especificación del estándar OKF para didáctica
│   ├── taxonomia_curricular_lomloe.md      # Grafo curricular y relaciones competenciales
│   ├── guia_situaciones_aprendizaje.md     # Fundamentos pedagógicos de las SDAs
│   └── guia_programaciones_didacticas.md   # Fundamentos de la planificación anual
├── plantillas/                          # Plantillas operativas oficiales
│   ├── plantilla_situacion_aprendizaje.md  # Plantilla enriquecida para SDAs (Infantil/Primaria/ESO/Bachillerato)
│   ├── plantilla_programacion_didactica.md # Plantilla enriquecida para PDs anuales de Régimen General
│   ├── plantilla_unidad_trabajo_sa_fp.md   # Plantilla oficial de SA-UT para Formación Profesional (Docente + Alumnado)
│   ├── plantilla_programacion_modulo_fp.md # Plantilla oficial de Programación de Módulo Profesional de FP
│   └── prompts/                         # Biblioteca modular de Prompts del Sistema
│       ├── prompt_maestro_arranque_agente.md # PROMPT MAESTRO 1: RÉGIMEN GENERAL (Infantil/Primaria/ESO/Bachillerato)
│       ├── prompt_maestro_arranque_agente_fp.md # PROMPT MAESTRO 2: FORMACIÓN PROFESIONAL (LOOIFP / RD 659/2023)
│       ├── prompt_maestro_arranque_agente_ere.md # PROMPT MAESTRO 3: ENSEÑANZAS DE RÉGIMEN ESPECIAL (ERE)
│       ├── prompt_01_deconstruccion_criterios.md
│       ├── prompt_02_elaboracion_rubricas_graduadores.md
│       ├── prompt_03_secuenciacion_programacion_anual.md
│       ├── prompt_04_desarrollo_sa_docente_merrill_dua.md
│       ├── prompt_05_sa_para_alumnado.md
│       ├── prompt_06_plan_apoyo_refuerzo_individualizado.md
│       ├── prompt_07_plan_recuperacion_pendientes.md
│       ├── prompt_08_herramienta_calificacion_canvas.md
│       ├── prompt_fp_01_relacion_ra_ce_productos.md          # [FP] Mapa de relaciones RA-CE-Productos
│       ├── prompt_fp_02_rubricas_tecnicas_graduadores.md     # [FP] Rúbricas técnicas con graduadores
│       ├── prompt_fp_03_secuenciacion_ut_modulo.md           # [FP] Secuenciación anual de UTs
│       ├── prompt_fp_04_desarrollo_ut_docente_taller_merrill.md # [FP] SA-UT docente (Merrill taller + DUA)
│       ├── prompt_fp_05_ut_para_alumnado_encargo_cliente.md  # [FP] SA-UT alumnado ("Encargo de Cliente")
│       ├── prompt_fp_06_plan_recuperacion_ra_pendientes_fp.md# [FP] Poda curricular y evaluación flexible
│       └── prompt_fp_07_herramienta_calificacion_canvas_fp.md# [FP] Canvas interactivo de calificación FP
├── scripts/                             # Herramientas de automatización, generación PDF y validación OKF
│   ├── generate_pdf_engine.py              # Motor de renderizado tipográfico A4
│   ├── build_all_checklists_pdf.py         # Generador de los checklists en PDF (Infantil, FP y ERE)
│   └── validate_okf.py                     # Validador automático de esquemas JSON, enlaces y sincronía de prompts
└── comunidades/                         # Base territorial completa por Comunidades Autónomas (17 CCAA + Ceuta y Melilla)
    ├── andalucia/, aragon/, asturias/, baleares/, canarias/, cantabria/, castilla_la_mancha/,
    ├── castilla_y_leon/, catalunya/, ceuta_y_melilla/, comunitat_valenciana/, extremadura/,
    ├── galicia/, la_rioja/, madrid/, murcia/, navarra/, pais_vasco/
    │   ├── README.md                    # Identificación del marco autonómico, contexto cultural y lingüístico
    │   ├── orientaciones_elaboracion_pd_sa.md # Guía metodológica adaptada a la CCAA y FP (evaluación, DUA)
    │   ├── plantilla_programacion_didactica.md # Plantilla oficial de PD anual adaptada (9 SDAs)
    │   └── plantilla_situacion_aprendizaje.md # Plantilla oficial de SDA adaptada (Merrill + DUA)
    └── canarias/
        ├── guias_oficiales/             # Documentos técnicos oficiales en PDF de referencia metodológica
        └── ejemplos/                    # Modelos de referencia didáctica
```

---

## 🔗 Sinergia con `nmarafo/open-lex-edu`

Este repositorio complementa y se apoya bidireccionalmente en el marco normativo de **[open-lex-edu](https://github.com/nmarafo/open-lex-edu)**:
* **open-lex-edu (696 normas OKF - Pilar Jurídico y Curricular Externo):** Proporciona el corpus legal completo, consolidado y auditado de la normativa educativa estatal y de las **17 Comunidades Autónomas más Ceuta y Melilla** en formato OKF (con el 100% de los decretos y órdenes de ordenación y currículos LOMLOE). Es la fuente obligatoria de la que se **extraen y calcan literalmente** los elementos curriculares (competencias específicas, criterios, saberes básicos, RAs y CEs).
* **OpenDidactia (Pilar Pedagógico y Operativo OKF):** Framework de ingeniería didáctica que proporciona las guías operativas, instrucciones metodológicas (David Merrill, DUA granular), rúbricas analíticas con graduadores, matrices de secuenciación anual, catálogos pedagógicos (efemérides, dinámicas cooperativas, rutinas de pensamiento), esquemas JSON de validación de programaciones y herramientas de aula.

---

## 📄 Licencia y Atribución

Este repositorio y todos sus contenidos se distribuyen bajo los términos de la licencia **[Creative Commons Atribución-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.es)**.

### Cláusula de Atribución Obligatoria
En cualquier obra derivada, adaptación o integración en sistemas informáticos o de inteligencia artificial, **debe incluirse la siguiente mención explícita**:

> *Basado en los repositorios [OpenDidactia](https://github.com/nmarafo/OpenDidactia) y [open-lex-edu](https://github.com/nmarafo/open-lex-edu) creados por **Norberto Martín Afonso**, distribuidos bajo licencia Creative Commons Atribución-CompartirIgual 4.0 Internacional (CC BY-SA 4.0).*
