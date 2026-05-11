# Plan: Redactar ACA 1 — Anteproyecto de Investigación (HealthAI Platform)

## Contexto

El usuario nunca ha redactado el ACA 1. El plazo oficial fue el 8 de mayo 2026 pero se procederá a redactarlo ahora (posible entrega tardía o como base sólida para ACA 2 que abre el 18 de mayo). El proyecto es HealthAI Platform: plataforma web de salud con arquitectura multi-agente IA en Go.

Los 6 componentes obligatorios del ACA 1 y cómo abordarlos:

---

## Componente 1: Descripción del Problema Real

**Problema a describir:**
Las personas con condiciones crónicas o que practican deporte llevan su salud de forma fragmentada: exámenes médicos en PDF sueltos, métricas de dispositivos wearables (Garmin/Polar) exportadas como CSV, y sensaciones corporales solo en la memoria. Ninguna herramienta centraliza y correlaciona estos tres tipos de datos para generar recomendaciones personalizadas.

**Estructura a redactar:**
- Contexto: brecha entre datos de salud disponibles y capacidad de interpretarlos
- Materia prima: información médica (valores clínicos), información física (HRV, VO2max, sueño) e información psicológica (sensaciones, ánimo)
- Acción principal: procesamiento y gestión integrada de información de salud heterogénea
- Herramientas tentativas: Claude API, Go + Gin, OCR (Tesseract), MySQL, arquitectura multi-agente

---

## Componente 2: Población Objetivo

**Universo:** Adultos entre 20-50 años en Colombia que tienen al menos un dispositivo wearable (Garmin, Polar, Fitbit) y se realizan exámenes médicos de rutina al menos una vez al año.

**Muestra representativa:** Usuarios del entorno cercano del investigador (amigos, familia, compañeros) — 5 a 15 personas con criterios:
- Criterio de inclusión: tener un dispositivo wearable activo, haberse hecho examen de laboratorio en el último año
- Criterio de exclusión: condiciones médicas graves que requieran seguimiento hospitalario continuo
- Accesibilidad: directamente accesibles para validar el prototipo

---

## Componente 3: Pregunta de Investigación

**Pregunta propuesta:**
"¿Cuál es la arquitectura, componentes, configuración y modo de funcionamiento de una plataforma web de salud integral que integre, mediante un sistema multi-agente de inteligencia artificial, el procesamiento automático de exámenes médicos, métricas de dispositivos wearables y registros de sensaciones corporales para generar recomendaciones de salud personalizadas para adultos activos en Colombia?"

**Cumple los criterios del docente:**
- Precisa y específica (nombra la arquitectura, los 3 tipos de datos)
- Solo respondible mediante un proyecto de ingeniería de sistemas
- Relevante para IS (procesamiento/gestión de información)
- Original (contexto específico: Colombia, adultos activos)

---

## Componente 4: Hipótesis (con estándar de calidad)

**Hipótesis propuesta:**
Una plataforma web construida con Go (Gin framework) y arquitectura multi-agente compuesta por tres agentes especializados —Médico, de Rendimiento Físico y Psicológico— coordinados por un Orquestador central, puede procesar automáticamente exámenes médicos (PDF/imagen vía OCR), importar métricas de dispositivos wearables (CSV/JSON) y registrar sensaciones corporales (energía, ánimo, síntomas), para generar recomendaciones de salud holísticas y personalizadas mediante la Claude API, almacenadas en MySQL y presentadas en una interfaz web con Templ + HTMX.

**Estándar de calidad: ISO/IEC 25010 (SQuaRE — Calidad de Sistemas y Software)**
- Características aplicadas: Funcionalidad, Fiabilidad, Usabilidad, Eficiencia de rendimiento, Seguridad
- Justificación de exclusiones: Portabilidad y Compatibilidad no se incluyen porque el prototipo es para entorno web moderno específico; Mantenibilidad se deja para versión post-grado

---

## Componente 5: Objetivo General

**"Implementar una plataforma web de salud integral, basada en arquitectura multi-agente con inteligencia artificial, para centralizar y correlacionar datos médicos, físicos y psicológicos de adultos activos en Colombia y generar recomendaciones de salud personalizadas, mediante Go, Claude API y tecnologías web modernas."**

Estructura: QUÉ (implementar plataforma) + PARA QUÉ (centralizar y correlacionar datos → generar recomendaciones) + CÓMO (Go, Claude API, tecnologías web)

---

## Componente 6: Objetivos Específicos (4)

1. **"Analizar los requerimientos funcionales y no funcionales del sistema de salud integral, para definir la arquitectura multi-agente y el modelo de datos, mediante técnicas de levantamiento de requisitos y modelado entidad-relación."**

2. **"Diseñar e implementar los módulos de ingesta de datos —procesamiento de exámenes médicos con OCR, importación de métricas wearable y registro de sensaciones corporales— para alimentar el pipeline de análisis, mediante Go y librerías especializadas."**

3. **"Construir el motor multi-agente compuesto por los agentes Médico, de Rendimiento Físico y Psicológico y su Orquestador central, para generar análisis especializados y recomendaciones holísticas, mediante la Claude API y el patrón de diseño orquestador-agente."**

4. **"Validar la plataforma con usuarios representativos de la muestra objetivo, para medir la calidad funcional y la utilidad percibida de las recomendaciones generadas, mediante pruebas de usabilidad y encuestas de satisfacción basadas en ISO 25010."**

---

## Plan de ejecución

**Archivo a crear:** `docus/aca1_healthai.pdf`

**Pasos:**
1. Redactar el contenido en Markdown temporal
2. Convertir a PDF con pandoc (`pandoc aca1_healthai.md -o docus/aca1_healthai.pdf`)
3. Usar como base para ACA 2 (que amplía estos mismos componentes)

**Archivos críticos:**
- `docus/aca1_healthai.md` — documento a crear
- `CLAUDE.md` — referencia del stack y arquitectura (aunque se ignora en esta sesión)

---

## Verificación

- [ ] Los 6 componentes presentes y completos
- [ ] Problema es real y específico (no genérico)
- [ ] Pregunta no tiene respuesta obvia y requiere ingeniería
- [ ] Hipótesis muestra los cursos/herramientas de la carrera aplicados
- [ ] Estándar de calidad identificado con justificación de exclusiones
- [ ] Objetivos tienen estructura QUÉ + PARA QUÉ + CÓMO con verbos de producto
- [ ] Población tiene universo + muestra + criterios de inclusión + accesibilidad
