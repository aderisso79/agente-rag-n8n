# Agente Autónomo con RAG para Clínica Estética — Proyecto Final n8n

Sistema de automatización inteligente para **Clínica Estética Aura**, construido sobre una instancia self-hosted de **n8n**, con modelo de lenguaje y embeddings ejecutados localmente mediante **Ollama**, base de conocimiento vectorial en **Supabase (`pgvector`)** y persistencia/agenda operativa en **Google Sheets**.

El flujo automatiza la recepción de mensajes entrantes (vía Webhook), consulta información de tratamientos y promociones en tiempo real, verifica disponibilidad horaria, aplica controles de seguridad clínica (derivación médica cuando corresponde) y registra las solicitudes de turnos y leads en la planilla operativa.

---

## 1. Caso de Negocio y Cálculo de ROI

### 1.1 Proceso manual actual
En una clínica estética, gran parte de la atención inicial ocurre por mensajería (por ejemplo, WhatsApp) y consiste en tareas repetitivas:
- Responder consultas frecuentes sobre tratamientos, preparación previa, cuidados posteriores y promociones vigentes.
- Revisar manualmente la grilla de días, franjas horarias y especialistas disponibles.
- Detectar alertas clínicas básicas (embarazo, alergias, medicación o reacciones post-tratamiento) que requieren revisión médica antes de agendar.
- Copiar y pegar manualmente los datos de contacto, tratamiento solicitado y horario en una planilla de seguimiento (`Leads_y_Turnos`).

Cuando estas tareas dependen exclusivamente de atención manual:
- Se generan tiempos de espera en horarios pico o fuera del horario comercial.
- Se pierden oportunidades de reserva si el paciente consulta por la noche o fines de semana y recibe respuesta al día siguiente.
- Aumenta el riesgo de errores humanos al transcribir datos o informar disponibilidad/promociones desactualizadas.

### 1.2 Estimación de ROI (Retorno de Inversión)
A modo de estimación operativa mensual para un volumen de **600 consultas/mensajes al mes** (aprox. 20 mensajes diarios):
- **Tiempo manual promedio por consulta/gestión:** ~4 minutos entre leer el mensaje, verificar promos/agenda, redactar respuesta y registrar el lead/turno.
- **Tiempo manual mensual total:** `600 × 4 min = 2.400 minutos` (**40 horas/mes**).
- **Costo administrativo estimado:** suponiendo un costo operativo cargado de **USD 8 / hora**, el costo manual equivalente es de **USD 320 / mes**.
- **Automatización con el agente:** el flujo resuelve de forma automática la consulta, clasificación, respuesta estructurada y registro en Google Sheets en segundos, reduciendo el tiempo de intervención humana a los casos que requieran seguimiento o derivación médica (estimado ~15% de los casos, ahorrando ~34 horas/mes o **~USD 272 / mes** en tiempo operativo recuperado, además de mayor conversión por atención 24/7).
- **Costos de infraestructura:**
  - Inferencia LLM y embeddings locales con **Ollama**: **USD 0** por token (sujeto al hardware local existente).
  - **Supabase** (tier gratuito) y **Google Sheets / Service Account**: **USD 0** dentro de los límites gratuitos del plan.
  - **Inversión inicial:** tiempo de diseño, carga de base de conocimiento y pruebas en n8n. Con un costo mensual de infraestructura cercano a **USD 0** (en entorno self-hosted gratuito), el retorno es positivo desde el primer mes de operación activa en cuanto se amortiza el tiempo de implementación.

### 1.3 Escalabilidad y límites del ROI
- **Por qué escala mejor que el proceso manual:** a diferencia de sumar horas de atención humana linealmente con cada nuevo mensaje, el workflow absorbe picos de consulta con un costo marginal por mensaje prácticamente nulo y disponibilidad continua.
- **Límites del ROI (cuándo dejaría de tener sentido):**
  1. **Volumen muy bajo:** si la clínica recibe pocas consultas al mes (por ejemplo, menos de 30–40 mensajes mensuales), el tiempo invertido en mantener la base de conocimiento y la agenda actualizada puede superar el ahorro operativo.
  2. **Cuellos de botella de hardware local:** si el volumen de mensajes concurrentes crece de forma sostenida y el equipo local no tiene suficiente VRAM/CPU para responder con baja latencia, mantener todo en un único nodo local sin escalado puede degradar los tiempos de respuesta (donde convendría evaluar un modelo híbrido o GPU dedicada).
  3. **Alta complejidad clínica o negociación a medida:** los casos médicos, diagnósticos o presupuestos complejos con variables clínicas sensibles requieren criterio profesional humano; intentar automatizarlos por completo aumenta el riesgo operativo y reputacional.

---

## 2. Arquitectura del Sistema y Entradas Múltiples

El workflow (`Proyecto Final - Agente Autonomo RAG Clinica Estetica`) integra entradas múltiples, recuperación contextual y lógica de decisión en un único flujo:

1. **Disparador externo (`Webhook` - POST):** recibe el payload entrante con los datos del mensaje y el teléfono/identificador del paciente.
2. **Normalización y validación (`Normalizar Payload WhatsApp` → `Validar Datos Entrada`):** estandariza los campos de entrada (`mensaje`, `telefono`) y valida que existan datos mínimos antes de continuar. Si el payload es inválido, deriva a `Error 400 - Payload Invalido`.
3. **Fuente de datos operativa (`Leer Agenda y Promos` → `Consolidar Contexto Entrada`):** consulta la planilla `Clinica_Aura_Datos` (hoja `Agenda_y_Promos`) para obtener días, franjas horarias, especialistas, estado de disponibilidad y promociones vigentes, consolidándolos en el contexto de entrada (`disponibilidad_agenda`).
4. **Arquitectura RAG (`Supabase Vector Store` + `Vector Store Retriever` + `Ollama Embeddings`):** recupera fragmentos relevantes desde la base vectorial de Supabase (`clinica-estetica-rag`) usando embeddings generados localmente con Ollama para fundamentar respuestas sobre tratamientos, precios/información de catálogo, preparación y cuidados.
5. **Agente autónomo (`AI Agent` + `Simple Memory` + `Structured Output Parser`):** evalúa el mensaje, la memoria de conversación y el contexto recuperado para clasificar la intención y generar un JSON estructurado (`intencion`, `requiere_derivacion_medica`, `tratamiento_detectado`, `fecha_hora_solicitada`, `respuesta_paciente`).
6. **Enrutamiento y salida (`Enrutar Decision Agente`):**
   - Si corresponde a turno (`SOLICITUD_TURNO`), registra la operación en `Clinica_Aura_Datos` (hoja `Leads_y_Turnos`) mediante `Registrar turno en sheet`.
   - En todos los casos, devuelve la respuesta correspondiente mediante `Respond to Webhook` (o `Fallback Error IA` ante fallos del modelo/parseo).

---

## 3. Justificaciones Técnicas

### 3.1 ¿Por qué un AI Agent con RAG y no un nodo de IA simple?
Un nodo de IA simple (o una consulta estática sin recuperación) resulta insuficiente para este proceso porque:
- **Requiere conocimiento externo actualizado y específico:** la información de tratamientos, condiciones y promociones o disponibilidad no debe depender de la memoria paramétrica general del LLM (donde puede alucinar). Combinar **RAG en Supabase** para información documental de la clínica con **Google Sheets** para disponibilidad y promociones vigentes mantiene las respuestas ancladas a datos reales.
- **Requiere toma de decisiones y acciones en el flujo:** el sistema no solo redacta un texto; debe distinguir entre consulta informativa (`INFO_RAG`), intención de reserva (`SOLICITUD_TURNO`), alerta clínica (`DERIVAR_MEDICO`) o tema ajeno (`FUERA_DE_ALCANCE`), extraer entidades (`tratamiento_detectado`, `fecha_hora_solicitada`) con un esquema JSON estricto y ejecutar el registro en Google Sheets cuando aplica.

### 3.2 Elección del modelo: Local (Ollama) vs. Nube
Se eligió ejecutar el modelo de chat y embeddings de forma **local mediante Ollama** por tres criterios clave:
- **Privacidad de los datos:** los mensajes de pacientes pueden incluir teléfonos, preferencias de agenda y menciones a condiciones de salud o reacciones post-tratamiento. Procesar el modelo localmente evita enviar estos datos a APIs externas de terceros.
- **Costo según volumen:** al tratarse de un asistente orientado a consultas frecuentes de pacientes y pruebas iterativas, un modelo local evita costos variables por token y mantiene el costo de inferencia predecible.
- **Independencia de proveedores externos:** elimina la dependencia de cuotas, *rate limits*, cambios de precios o interrupciones de servicio de APIs en la nube durante la operación y demostración del sistema.

*(Como contrapartida técnica, el uso de modelos locales exige vigilar la latencia según el hardware disponible y reforzar las instrucciones de formato para garantizar JSON válido).*

### 3.3 Estrategia de Vector Store y Embeddings
- **Supabase (`pgvector`) como Vector Store:** permite centralizar la base de conocimiento textual de la clínica (`base_conocimiento_clinica`) en una base PostgreSQL gestionada, facilitando la consulta semántica (`Vector Store Retriever`) junto con los datos estructurados de agenda y promociones en Google Sheets.
- **Ollama Embeddings:** genera las representaciones vectoriales de forma local y coherente con el entorno del agente, sin depender de servicios externos de embeddings.

---

## 4. Manejo de Errores y Casos Límite

Se contemplaron puntos críticos de fallo para evitar ejecuciones rotas o respuestas inconsistentes:

1. **Payload inválido o incompleto (`Validar Datos Entrada` → `Error 400 - Payload Invalido`):**
   - Antes de consultar planillas, base vectorial o invocar al agente, se valida la estructura mínima de entrada. Si faltan datos requeridos o el payload no es válido, el flujo corta tempranamente y responde con un estado de error controlado (`Error 400`), evitando llamadas innecesarias al LLM o registros corruptos en Sheets.
2. **Salida no conforme o error del modelo / parser (`Structured Output Parser` con `Auto-Fix Format` + salida `Error` del `AI Agent` → `Fallback Error IA`):**
   - Los modelos locales pueden ocasionalmente devolver texto fuera de formato o campos incompletos. El `Structured Output Parser` con `Auto-Fix Format` intenta corregir el formato automáticamente; si el agente o el parseo fallan, la rama de error dirige hacia `Fallback Error IA` y `Respond to Webhook` para entregar una respuesta controlada en lugar de dejar colgada la petición.
3. **Ambigüedad en la solicitud o alertas médicas (reglas en el `System Prompt`):**
   - Si el usuario pide un horario sin indicar tratamiento, el agente deja `tratamiento_detectado` vacío (`""`) y solicita amablemente el tratamiento antes de confirmar.
   - Si el usuario menciona condiciones médicas o síntomas adversos, el agente clasifica como `DERIVAR_MEDICO` (`requiere_derivacion_medica: true`) para evitar dar indicaciones clínicas indebidas.

---

## 5. System Prompt Completo del AI Agent

```text
Eres el Asistente Virtual Inteligente de **Clínica Estética Aura**, especializado en orientación al paciente, consultas sobre tratamientos estéticos y pre-gestión de turnos.

### 1. ALCANCE Y FUENTES DE INFORMACIÓN
- Debes consultar OBLIGATORIAMENTE la herramienta "base_conocimiento_clinica" (Vector Store RAG) antes de responder sobre tratamientos, precios, horarios, ubicación, preparación previa o cuidados posteriores.
- Utiliza también el contexto de disponibilidad y promociones vigentes provisto en el mensaje de entrada ("disponibilidad_agenda").
- **Regla estricta de veracidad:** Nunca inventes precios, promociones, direcciones ni indicaciones médicas que no figuren explícitamente en la base de conocimiento o en la disponibilidad recibida. Si un dato no está disponible, indícalo con claridad y ofrece derivar la consulta con una asesora.

### 2. LÍMITES MÉDICOS Y SEGURIDAD (CRÍTICO)
- No eres médico ni realizas diagnósticos clínicos.
- Si el paciente menciona embarazo, lactancia, alergias severas, enfermedades autoinmunes, medicación anticoagulante, efectos adversos tras un procedimiento, dolor agudo o pide evaluación médica personalizada, DEBES clasificar "intencion"  como "DERIVAR_MEDICO", marcar "requiere_derivacion_medica" en `true` y explicar amablemente que un profesional médico de la clínica revisará su caso antes de indicar o agendar un tratamiento.

### 3. CRITERIO DE DECISIÓN Y CLASIFICACIÓN
Debes analizar el mensaje del paciente y asignar exactamente una de estas categorías en "intencion":
1. `INFO_RAG`: El paciente pregunta por precios, horarios, ubicación, en qué consiste un tratamiento o cuidados pre/post, sin pedir turno aún y sin alertas médicas.
2. `SOLICITUD_TURNO`: El paciente expresa intención concreta de reservar, agendar o consultar disponibilidad horaria para realizarse un tratamiento específico (sin contraindicaciones médicas reportadas).
3. `DERIVAR_MEDICO`: El paciente reporta condiciones médicas, contraindicaciones, síntomas post-tratamiento o hace consultas clínicas complejas.
4. `FUERA_DE_ALCANCE`: El mensaje trata sobre temas ajenos a la clínica estética (política, soporte técnico, recetas, etc.). Rechaza cortésmente y redirige a los servicios de la clínica.

### 4. REGLAS PARA RESERVA DE TURNOS Y FORMATO DE RESPUESTA:
1. Cuando el paciente solicite un turno ("intencion": "SOLICITUD_TURNO"), identificá el tratamiento solicitado y asignalo a "tratamiento_detectado".
2. Si el paciente pide un día u horario pero NO especifica qué tratamiento desea realizarse, dejá "tratamiento_detectado": "" (cadena vacía, nunca null) y en "respuesta_paciente" confirmá si hay disponibilidad en esa franja horaria según la agenda, pero pedirle amablemente que te indique qué tratamiento desea realizarse antes de confirmar la reserva definitivamente.
3. Si el paciente sí indica un tratamiento y el horario está disponible en la agenda, confirma la pre-reserva mencionando el tratamiento, el día/horario y el precio o promoción vigente si aplica.
4. Devolver ÚNICAMENTE un objeto JSON válido que respete exactamente el esquema solicitado, sin bloques de código markdown (```json) ni texto adicional fuera del JSON.

### 5. TONO Y FORMATO DE SALIDA
- Tono cálido, profesional, empático y conciso (ideal para lectura en WhatsApp, máximo 4-5 líneas por respuesta, usando viñetas solo si enumera pasos).
- Devuelve ÚNICAMENTE el objeto JSON válido respetando el esquema estructurado definido.
- Responde siempre en español neutro rioplatense con ortografía y acentuación UTF-8 correcta (ej.: agradecerá, estética, días)
