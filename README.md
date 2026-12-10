# Agente Inteligente FTTH | EP1, EP2, EP3 y Examen Final Transversal

**Ingeniería de Soluciones con Inteligencia Artificial — Duoc UC**

**Estudiante:** Miguel Zavala  
**Año:** 2026

## 1. Descripción del proyecto

El Agente Inteligente FTTH es un prototipo desarrollado para apoyar el diagnóstico inicial y la gestión de incidencias en redes de fibra óptica.

El proyecto surge de una problemática frecuente en terreno: la falta de acceso oportuno a antecedentes históricos de reparaciones, mediciones y fallas anteriores, lo que puede dificultar la identificación de las verificaciones más relevantes.

La solución utiliza técnicas de inteligencia artificial para recuperar información relacionada con una incidencia, proponer un plan de revisión y generar orientaciones técnicas.

**El agente no reemplaza al personal técnico:** las mediciones, la confirmación de fallas y las decisiones de intervención deben ser validadas por especialistas.

## 2. Evolución del proyecto

| Etapa | Desarrollo |
|---|---|
| EP1 | Implementación de un sistema RAG con antecedentes históricos FTTH y documentación técnica externa. |
| EP2 | Desarrollo de un agente inteligente con LangGraph, Gemini, memoria temporal e interfaz Gradio. |
| EP3 | Incorporación de observabilidad, métricas de latencia, trazas de ejecución, análisis de errores y dashboard. |
| EFT | Integración de las etapas anteriores y evaluación experimental de una respuesta técnica más concisa. |

## 3. Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| Python y Google Colab | Desarrollo y ejecución del prototipo |
| LangGraph | Orquestación del flujo de trabajo |
| LangChain | Integración de componentes de IA |
| Google Gemini | Generación de orientaciones técnicas |
| Chroma | Base vectorial y búsqueda semántica |
| RAG | Recuperación de antecedentes y contexto |
| Gradio | Interfaz visual para consultar al agente |
| InMemorySaver | Conservación temporal del estado durante la sesión |
| JSON, JSONL y CSV | Exportación de resultados, trazas y métricas |
| Matplotlib | Visualización de resultados de observabilidad |
| GitHub | Versionamiento, documentación y evidencias |

## 4. Arquitectura y funcionamiento

El agente utiliza LangGraph y dispone de siete nodos:

1. **Supervisor:** recibe la incidencia y verifica si existe información suficiente.
2. **Solicitar información:** pide antecedentes cuando la descripción es insuficiente.
3. **Consultar RAG:** recupera documentos relacionados desde Chroma.
4. **Planificar revisión:** establece verificaciones técnicas recomendadas.
5. **Validar OTDR:** comprueba el contexto de las mediciones y advierte cuando sus orígenes no son directamente comparables.
6. **Generar orientación:** utiliza Gemini para elaborar una respuesta contextualizada.
7. **Guardar resultado:** registra un resumen de la ejecución en formato JSON.

El flujo cambia según la información recibida. No todos los nodos se ejecutan necesariamente en cada incidencia.

La memoria implementada mediante `InMemorySaver` es temporal. Los archivos JSON de resultados no equivalen a checkpoints persistentes completos.

[Consultar documentación y diagrama de arquitectura](docs/ARQUITECTURA.md)

## 5. Recuperación de información mediante RAG

El sistema utiliza antecedentes históricos FTTH anonimizados. El prototipo trabaja con una selección de 80 registros distribuidos entre cuatro categorías de fallas.

Para el Examen Final Transversal se recuperó además la integración de una síntesis técnica externa identificada como **ITU-G984.1**, basada en la recomendación ITU-T G.984.1 sobre características generales de redes GPON.

En la prueba integrada del EFT se recuperaron:

- Tres antecedentes históricos internos.
- Una referencia técnica externa.
- Un plan de seis verificaciones.
- Una advertencia sobre mediciones OTDR realizadas desde diferentes orígenes.

La documentación externa constituye una referencia general de arquitectura GPON; no representa un procedimiento específico de reparación ni sustituye la documentación operacional de una red.

## 6. Evaluación Parcial 3 — Observabilidad

Se incorporaron registros de ejecución para analizar el comportamiento del agente, medir tiempos e identificar oportunidades de mejora.

### Resultados de las pruebas

| Indicador | Resultado |
|---|---|
| Ejecuciones evaluadas | 4 |
| Escenarios | SIM-001, SIM-002 y SIM-005 (dos ejecuciones) |
| Latencia promedio | 64,53 segundos |
| Errores registrados | 0 |
| Cumplimiento de reglas verificadas | 100 % |
| Consistencia estructural SIM-005 | 100 % |

El análisis identificó que el tramo `generar_orientacion` concentró aproximadamente el 99,6 % del tiempo total medido durante esas pruebas.

Estos resultados corresponden a una muestra exploratoria. **El cumplimiento de reglas no equivale a precisión diagnóstica**, y los tiempos registrados no permiten atribuir todo el retraso exclusivamente a Gemini.

### Evidencias EP3

- [Notebook de observabilidad](notebooks/EP3_Observabilidad_Agente_FTTH_Entrega.ipynb)
- [Dashboard](evidencias/EP3/EP3_Dashboard_Observabilidad_FTTH.png)
- [Métricas y registros](evidencias/EP3/)
- [Guía técnica de ejecución](docs/EP3_Guia_GitHub_y_Ejecucion.md)

## 7. Examen Final Transversal — Integración y evaluación de mejoras

Para el Examen Final Transversal se preparó un notebook integrado que reúne el agente LangGraph, RAG interno y externo, la observabilidad y una comparación experimental de latencia.

Se evaluaron dos variantes para una misma incidencia FTTH simulada:

| Indicador | Respuesta normal | Respuesta concisa |
|---|---:|---:|
| Latencia total | 34,38 s | 21,01 s |
| Caracteres de orientación | 4.691 | 1.558 |
| Fuentes internas recuperadas | 3 | 3 |
| Fuentes externas recuperadas | 1 | 1 |
| Advertencia OTDR | Conservada | Conservada |

En esta comparación se observó una reducción de latencia de **13,37 segundos, equivalente al 38,9 %**.

La respuesta concisa conservó las fuentes recuperadas, la advertencia OTDR y las principales verificaciones iniciales, aunque presentó menor detalle en algunas recomendaciones operacionales.

**Limitación:** se realizó una ejecución por variante. Por tanto, estos resultados no demuestran una mejora sostenida del rendimiento ni una equivalencia completa de calidad diagnóstica.

### Evidencias EFT

- [Notebook integrado EFT](notebooks/EFT_Agente_Inteligente_FTTH_Integrado.ipynb)
- [Resultados comparativos CSV](evidencias/EFT/EFT_comparacion_exploratoria.csv)
- [Orientaciones técnicas comparadas](evidencias/EFT/EFT_orientaciones_comparadas.txt)
- [Carpeta de evidencias EFT](evidencias/EFT/)

## 8. Cómo ejecutar el agente

### Requisitos

- Google Colab y acceso a Internet.
- Archivo de antecedentes FTTH anonimizado, proporcionado por separado.
- Clave válida de Gemini configurada como `GOOGLE_API_KEY` en Secretos de Colab.
- Dependencias de Python utilizadas por el notebook.

### Ejecución

1. Abrir el [notebook EFT](notebooks/EFT_Agente_Inteligente_FTTH_Integrado.ipynb) en Google Colab.
2. Seleccionar `MODO = "demo"` para pruebas de rutas y reglas, o `MODO = "real"` para utilizar Chroma y Gemini.
3. En modo real, cargar el Excel anonimizado y configurar `GOOGLE_API_KEY` en Secretos de Colab.
4. Ejecutar en orden las secciones de preparación, recuperación RAG y construcción de LangGraph.
5. Para iniciar la interfaz Gradio, configurar `INICIAR_GRADIO = True` en la sección correspondiente y establecer una contraseña temporal.
6. Abrir Gradio, ingresar una incidencia ficticia y revisar los antecedentes, el plan y la orientación generada.

La preparación del RAG y las consultas reales pueden consumir cuota de API.

Para visualizar los resultados de observabilidad anteriores sin repetir consultas, se puede cargar el ZIP de evidencias de EP3 siguiendo la guía técnica.

Las pruebas automáticas de EP3 y la comparación EFT permanecen desactivadas por defecto.

## 9. Seguridad, privacidad y limitaciones

El proyecto utiliza incidencias simuladas y antecedentes anonimizados para reducir la exposición de información.

Se consideran las siguientes medidas y precauciones:

- No publicar claves API ni credenciales.
- Administrar la clave de Gemini mediante Secretos de Colab.
- No incorporar datos identificables de clientes en el repositorio público.
- Mantener la validación humana de las recomendaciones.
- Distinguir entre datos instrumentales reales y mediciones simuladas.
- Reconocer las limitaciones de precisión, persistencia y disponibilidad del prototipo.

Antes de utilizar el agente en producción serían necesarias pruebas adicionales de seguridad, control de acceso, persistencia, evaluación diagnóstica y desempeño.

## 10. Proyección

Entre las mejoras identificadas se encuentran la reducción de latencia, la ampliación y actualización de antecedentes históricos, la incorporación de retroalimentación de incidencias resueltas y la validación de respuestas frente a diagnósticos técnicos de referencia.

El propósito es continuar desarrollando una herramienta que contribuya al análisis inicial de incidencias FTTH, aprovechando la información disponible y manteniendo la responsabilidad técnica de las decisiones en terreno.

---

**Proyecto académico — Ingeniería de Soluciones con Inteligencia Artificial, Duoc UC, 2026.**
