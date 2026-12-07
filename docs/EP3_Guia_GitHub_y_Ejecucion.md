# EP3 — Observabilidad del Agente Inteligente FTTH

**Ingeniería de Soluciones con Inteligencia Artificial · ISY0101**  
**Continuidad de EP1 y EP2 — Evaluación Parcial 3**

## Archivos para la entrega

- `notebooks/EP3_Observabilidad_Agente_FTTH_Entrega.ipynb`: notebook principal con siete nodos LangGraph, RAG y Gemini, instrumentación integrada, análisis de trazas y dashboard. **No requiere el complemento `.py` separado**.
- `evidencias/EP3/EP3_resumen_metricas.csv`: resumen de cuatro ejecuciones observadas.
- `evidencias/EP3/EP3_detalle_nodos.csv`: registros por nodo (21 eventos).
- `evidencias/EP3/trazas_nodos.jsonl`: registro de trazabilidad sin prompts ni respuestas.
- `evidencias/EP3/EP3_resumen_evaluacion.json`: indicadores agregados y advertencias metodológicas.
- `evidencias/EP3/EP3_Dashboard_Observabilidad_FTTH.png`: captura exportada del dashboard.
- `evidencias/EP3/EP3_Evidencias_Observabilidad_FTTH.zip`: respaldo de los cinco archivos anteriores. Se puede cargar tal cual en Colab.

## Lectura de los resultados de referencia

**Fecha de ejecución:** 7 de diciembre de 2026. Cuatro ejecuciones para tres escenarios de incidentes ficticios (SIM-001, SIM-002 y dos repeticiones de SIM-005) en modo `real`, con Chroma y Gemini realmente invocados. La muestra de RAG contenía 80 antecedentes anonimizados.

| Escenario | Latencia total (ms) | Nodos | Resultado |
|---|---:|---:|---|
| SIM-001 | 26,41 | 3 | Sin descripción: solicita información |
| SIM-002 | 145.348,41 | 6 | Recuperación, planificación y orientación |
| SIM-005 (1) | 60.487,39 | 6 | Advertencia por orígenes OTDR diferentes |
| SIM-005 (2) | 52.249,21 | 6 | Repetición de la misma ruta estructural |

**Indicadores:** latencia media 64.527,86 ms; errores de ejecución 0 de 4; cumplimiento de reglas verificadas 100 %; consistencia estructural SIM-005 100 %; tiempo promedio del nodo `generar_orientacion` 85.698,34 ms en tres invocaciones. El RSS es memoria del proceso Python, no exclusivamente del agente.

**Limitaciones:** el porcentaje de cumplimiento **no** mide precisión del diagnóstico. Cuatro pruebas no permiten inferir tasas generales de error. Los tiempos por nodo se aproximan a partir de intervalos entre eventos de LangGraph. Las mediciones OTDR del caso SIM-005 son **simuladas** y no se puede localizar una falla real sumando/restando distancias con distintos orígenes.

## Cómo ejecutar en Google Colab (sin consumir Gemini)

1. Abrir `notebooks/EP3_Observabilidad_Agente_FTTH_Entrega.ipynb` con Google Colab.
2. En la primera celda de configuración, cambiar `MODO = "real"` por `MODO = "demo"`.
3. En **Archivos** de Colab subir `EP3_Evidencias_Observabilidad_FTTH.zip` a `/content/`.
4. Dejar `EJECUTAR_LOTE_EP3 = False` y `INICIAR_GRADIO = False`.
5. Ejecutar las celdas en orden. El notebook leerá el ZIP y reconstruirá el dashboard. **En este caso se están visualizando mediciones históricas del modo real**, no midiendo una nueva ejecución demo.

## Cómo ejecutar en modo real (requiere datos y API)

1. Cambiar `MODO = "real"` en la configuración y reiniciar la sesión si antes se probó demo.
2. Subir a `/content/` el archivo original **anonimizado** `EP1_FTTH_Base_Trabajo_Inicial (2).xlsx` con la hoja `FTTH_Base_Trabajo` y las columnas necesarias.
3. Configurar `GOOGLE_API_KEY` en **Secretos de Colab** con acceso habilitado al notebook.
4. Ejecutar las secciones 1–6 para construir RAG y LangGraph. Esta preparación puede hacer llamadas de embeddings a Gemini y consumir cuota.
5. Para **repetir** las pruebas de observabilidad, cambiar `EJECUTAR_LOTE_EP3 = True`. Esto genera cuatro ejecuciones y puede invocar tres veces a Gemini. No activarlo innecesariamente si se quieren conservar los datos ya registrados.
6. Para mostrar la interfaz Gradio de EP2, activar `INICIAR_GRADIO = True` solo si se necesita; si falta Gradio, instalarlo (`pip install gradio`), y establecer una contraseña temporal. No publicar la URL ni credenciales.

## Privacidad, seguridad y reproducibilidad

- Nunca subir el Excel fuente original sin revisar obligaciones de confidencialidad, la clave API, el archivo de secretos de Colab ni mensajes de clientes.
- El notebook está **limpio de salidas guardadas** y no incluye la clave API.
- Los registros de observabilidad se limitan a identificadores sintéticos, latencias, estados, nombres de nodos y mediciones de memoria del proceso.
- `InMemorySaver` mantiene checkpoints durante la sesión pero no ofrece persistencia después de reiniciar Colab. Los JSON externos no equivalen a checkpoints completos.
- Las dependencias se instalan o importan desde la primera sección; no están todas fijadas a versiones exactas. Para un entorno de producción, definir un archivo de dependencias bloqueadas y una matriz de compatibilidad.
- La validación de ejecución desde cero en Colab **debe completarse por el estudiante**; el código fue compilado y la reproducción de las métricas guardadas se probó separadamente sin Google/Gemini.

## Componentes de la entrega EP3

La pauta pide al menos tres métricas, análisis de logs, dashboard, recomendaciones basadas en observaciones, informe de cinco páginas como máximo y documentación de la ejecución. El informe, las justificaciones técnicas, las conclusiones y las reflexiones individuales deben ser elaboradas por el estudiante, con declaración del apoyo de IA cuando corresponda.
