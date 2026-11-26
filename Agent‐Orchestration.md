# Agent Orchestration

## 1. Objetivo

Explorar cómo funciona la orquestación de agentes de inteligencia artificial mediante un ejercicio práctico relacionado con el análisis de investigaciones sobre forecasting de criptomonedas.

El ejercicio busca comprender cómo distintos agentes pueden colaborar, intercambiar información y revisar críticamente sus respuestas.

## 2. Arquitectura propuesta

El sistema está compuesto por tres roles:

### Agente 0 — Orquestador
- Coordina el flujo de trabajo.
- Asigna tareas al investigador.
- Envía las conclusiones al revisor crítico.
- Gestiona una ronda de corrección.
- Presenta el resultado final.

### Agente 1 — Investigador
- Analiza el texto proporcionado.
- Identifica resultados y conclusiones.
- Genera afirmaciones basadas en la información disponible.
- Revisa sus respuestas según las observaciones recibidas.

### Agente 2 — Revisor crítico
- Evalúa las conclusiones del investigador.
- Identifica afirmaciones sin evidencia.
- Detecta generalizaciones y posibles alucinaciones.
- Solicita correcciones justificadas.

## 3. Flujo de comunicación

1. El orquestador recibe el texto de investigación.
2. El investigador analiza la información.
3. El orquestador transmite las conclusiones al revisor crítico.
4. El revisor identifica errores o afirmaciones no justificadas.
5. El investigador recibe las observaciones y corrige su respuesta.
6. El orquestador reúne los resultados y genera el informe final.

## 4. Ejercicio de prueba

Se utilizará un ejemplo ficticio sobre modelos de forecasting de Bitcoin.

**Texto de prueba:**

Un estudio experimental evaluó SVR y LSTM utilizando precios diarios de Bitcoin entre 2022 y 2023. SVR obtuvo un RMSE de 140 y LSTM un RMSE de 120. No se evaluaron otras criptomonedas ni datos horarios.

**Afirmación que se pondrá a prueba:**

LSTM es superior para todas las criptomonedas.

**Resultado esperado:**

El revisor debería identificar que la afirmación no está justificada, ya que el ejemplo solamente presenta resultados para Bitcoin.

## 5. Metodología de pruebas

Se realizarán pruebas individuales y posteriormente una prueba conjunta:

1. Prueba del agente investigador.
2. Prueba del revisor crítico.
3. Prueba de la comunicación entre agentes.
4. Ejecución del flujo completo.
5. Evaluación de errores y correcciones.

## 6. Resultados

Pendiente de completar después de ejecutar las pruebas.

## 7. Próximos pasos

- Implementar y ejecutar el ejercicio en Python desde VS Code.
- Registrar las entradas y salidas de cada agente.
- Evaluar si el revisor detecta la afirmación incorrecta.
- Añadir capturas y resultados reales.
- Explorar su posible aplicación a papers científicos de la investigación.

## 8. Relación con la investigación

Este ejercicio es una prueba exploratoria del uso de agentes de IA para apoyar el análisis de literatura científica. A futuro podría utilizarse para extraer metodologías, identificar datasets, comparar modelos predictivos y verificar afirmaciones de artículos académicos.