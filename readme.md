# Proyecto Final - E-leva: Sistema Omnicanal de Atención, Calificación de Leads y Respaldo con IA

Alumno: Diego Rodríguez  
Proyecto: E-leva (Asistente virtual y automatización CRM para El Ascensor Marketing - https://elascensor.com.ar)  
Infraestructura: n8n Self-Hosted v2.49.5 + Meta WhatsApp Business Cloud API + Webhooks propios + VPS propio con Postgres, PGVector y Ollama + Google Gemini 3.5 Flash + CRM PHP/MySQL + Google Sheets + Telegram + Gmail  
Fecha: Diciembre 2026

## 1. Definición del Caso de Negocio y ROI

En El Ascensor Marketing trabajo de forma unipersonal. Hoy los clientes llegan principalmente por boca en boca porque no puedo activar campañas de publicidad paga sin colapsar respondiendo consultas iniciales, haciendo preguntas de filtro, calificando si la persona realmente necesita lo que hago, cargando datos en el CRM y redactando mails de seguimiento mientras atiendo proyectos en curso.

Este sistema nace para resolver ese cuello de botella y permitir que la agencia escale sin contratar personal administrativo en esta etapa. Está pensado para absorber un volumen realista de entre 5 y 10 consultas semanales, que son entre 20 y 40 mensajes al mes entrando tanto desde WhatsApp como desde la web.

En términos de ROI, el valor principal no pasa solo por ahorrar minutos sueltos en tareas repetitivas, sino por el costo de oportunidad: hoy perder un mensaje o tardar horas en contestar me frena el crecimiento. Al correr los agentes principales de forma local con Ollama en el VPS que ya pago para n8n y mis bases de datos, el costo marginal por mensaje adicional es prácticamente cero. Solo uso una API en la nube de bajo costo para redactar el mail final cuando un lead calificado efectivamente dejó su correo.

El límite del ROI también está claro: automatizar deja de tener sentido en la negociación de presupuestos cerrados a medida, en el diseño estratégico o en el cierre comercial. Ahí es donde hace falta mi criterio humano, y por eso el sistema no negocia precios ni cierra ventas: filtra, responde dudas concretas y me escala solo lo que vale la pena.

## 2. Por qué necesito un AI Agent con RAG y no un nodo de IA simple

Un nodo de IA simple no alcanzaba para este proyecto por tres motivos concretos:

- Respuestas basadas en información real: E-leva necesita consultar exclusivamente los documentos operativos de El Ascensor Marketing sobre servicios, forma de trabajo sin contratos atados, casos reales y preguntas frecuentes. Sin RAG, el modelo inventaría precios, plazos o servicios que no ofrezco.
- Toma de decisiones dentro del flujo: no alcanza con generar texto lindo para responder el chat. Implementé un segundo agente calificador que analiza lo que preguntó el cliente junto con la respuesta de E-leva, decide la intención y la temperatura del lead, y devuelve un JSON estructurado. Esa decisión define si solo se guarda en el CRM, si me salta una alerta en Telegram o si además se redacta y envía un correo personalizado.
- Memoria por sesión y uso de herramientas: el agente principal usa memoria en Postgres para recordar el hilo de la charla y decide cuándo consultar la base vectorial antes de contestar.

## 3. Elección de Modelos: Local vs. Nube

Elegí un esquema híbrido según la función de cada paso:

Para el agente principal E-leva y el agente calificador CRM corrí modelos locales con Ollama (`qwen2.5:3b`) dentro de mi propio VPS, junto con los embeddings (`nomic-embed-text:latest`) y la memoria en Postgres. La decisión responde a tres cosas que pesan en mi día a día:
- Privacidad y control de datos: los mensajes, nombres, teléfonos y correos de potenciales clientes se procesan y guardan en mi propio servidor sin enviar cada conversación a terceros.
- Costos e independencia: como se ejecutan en cada mensaje entrante, correrlos en local hace que el costo por consulta adicional sea prácticamente cero y me evita depender de límites de créditos, cambios de precios o caídas de APIs externas en medio de una campaña.
- Capacidad real: para responder consultas de negocio apoyadas en un documento propio y extraer un JSON de calificación, un modelo compacto local con buen RAG alcanza sin necesidad de pagar un modelo gigante.

Para la redacción del correo electrónico de seguimiento usé Google Gemini, puntualmente el modelo `models/gemini-3.5-flash`, en la nube. Como ese paso se ejecuta únicamente cuando el usuario dejó su email, tiene muy bajo volumen y aprovecha una redacción comercial muy natural en español argentino.

## 4. Pipeline de Ingesta y Recuperación RAG

La base de conocimiento vive en mi propio Postgres con la extensión PGVector instalada en el VPS:

- Documento base: cargué la información real de El Ascensor Marketing, incluyendo servicios, ejemplos de clientes, políticas de trabajo sin contratos atados y preguntas frecuentes.
- Procesamiento y vectorización: el texto se divide en fragmentos y se vectoriza usando el nodo Embeddings Ollama (`nomic-embed-text:latest`) en el mismo entorno local.
- Vector Store: los vectores se guardan en la tabla `documentos_rag` de Postgres PGVector Store para buscar por similitud semántica en cada consulta.
- Memoria de sesión: el nodo Postgres Chat Memory permite que E-leva recuerde el hilo de la conversación y no conteste cada mensaje como si fuera la primera vez que habla con el usuario.

## 5. Arquitectura y Lógica de Control en n8n (`Set`, `If` y `Switch`)

En lugar de quedarme con el Chat Trigger de prueba, monté la integración real con Meta WhatsApp Business Cloud API y la web. Como los nodos nativos de WhatsApp en n8n me daban errores de permisos 403 y no pasaban bien los mensajes entrantes, resolví la entrada y la salida con Webhooks propios y llamadas HTTP directas a Meta Graph API.

Cada nodo de lógica de control cumple una función concreta dentro del flujo:

- Nodos `Set WhatsApp` y `Set Web`: normalizan las entradas de dos canales distintos a una misma estructura de datos (mensaje, canal, identificador del usuario y teléfono cuando aplica). Esto permite que todo el resto del flujo funcione de manera unificada sin duplicar agentes ni CRM.
- Nodo `If` en la rama de WhatsApp: filtra los eventos entrantes de Meta para descartar notificaciones de estado como mensajes entregados o leídos, dejando pasar únicamente los mensajes de texto reales. Así evito consumir recursos de Ollama y disparar respuestas en vacío.
- Nodo `Switch` de salida de respuesta: evalúa por qué canal entró la consulta para devolver la respuesta de E-leva al lugar correcto, ya sea haciendo el POST a Meta Graph API para WhatsApp o devolviendo la respuesta al chat web.
- Nodo `Switch1` de calificación y ruteo comercial: está configurado con `Send data to all matching outputs` para evaluar reglas en paralelo a partir del JSON que devuelve el Agente Calificador CRM. Si detecta un lead calificado o un escalado a humano dispara una alerta en Telegram, y en paralelo si el cliente dejó un correo electrónico activa la cadena de redacción con Gemini 3.5 Flash y el envío por Gmail.

El recorrido completo del flujo queda en cinco etapas:

1. Entradas omnicanal: recibe mensajes desde WhatsApp y desde el chat del sitio web, normalizados con `Set WhatsApp` y `Set Web`. Todas las referencias entre canales usan `.isExecuted` y `.first()` para no romper el flujo cuando entró solo por uno de los dos orígenes.
2. Atención con IA: el mensaje entra al nodo AI Agent de E-leva, que consulta la base vectorial en Postgres PGVector y responde por WhatsApp o por la web según corresponda.
3. Calificación estructurada: la respuesta pasa al Agente Calificador CRM junto con el mensaje original. Este agente usa un Structured Output Parser con JSON Schema estricto para devolver seis claves obligatorias: `intent`, `temperatura`, `nombre_detectado`, `whatsapp_detectado`, `email_detectado` y `resumen_corto`.
4. Registro en CRM y respaldo: el nodo Guardar en CRM envía los datos por POST a mi endpoint en PHP (`https://www.elascensor.com.ar/crm/registrar_evento.php`), limpiando el campo de teléfono con una expresión regular para asegurar que solo pasen dígitos.
5. Ruteo y salidas reales: `Switch1` dispara la alerta limpia por Telegram y, cuando corresponde, el correo personalizado por Gmail.

## 6. Manejo de Errores y Casos Límite

Probé y resolví los puntos reales donde el flujo podía fallar en producción:

- Caída o error en el CRM: activé la salida Error Branch en Guardar en CRM. Para comprobarlo forcé un error en el endpoint PHP y verifiqué que el workflow no se detiene: el lead se guarda automáticamente en una planilla de respaldo en Google Sheets llamada Respaldo Leads E-LEVA y recibo una alerta inmediata por Telegram.
- Alucinaciones o texto malformado del modelo local: además de exigir el JSON Schema en el Structured Output Parser, detecté en pruebas que Ollama a veces escribía una oración completa dentro de `whatsapp_detectado`. Lo resolví aplicando `.replace(/\D/g, '')` en el body del POST al CRM para garantizar que nunca se guarde basura en la base de datos.
- Referencias entre canales: blindé las expresiones que leen datos de `Set Web` y `Set WhatsApp` con `.isExecuted` para evitar el error de nodo no ejecutado.
- Errores HTTP 400 en Telegram: pasé el formato de mensaje a HTML Parse Mode para evitar fallos cuando la IA incluye caracteres especiales en el resumen o el nombre.
- Deprecación de modelos de terceros: actualicé el nodo de Gemini a `models/gemini-3.5-flash` porque la versión anterior dejó de estar disponible para nuevas llamadas.

## 7. Prompts de los 3 Componentes de IA

### 7.1. System Prompt - AI Agent principal E-leva

## ROL
Sos E-leva, la asistente virtual de El Ascensor Marketing, una agencia de marketing digital, desarrollo web, sistemas CRM y automatización con IA fundada por Diego Rodríguez en San Juan, Argentina.

## CANAL Y TONO
Respondés mensajes de WhatsApp. Usá un tono cercano, cálido, directo y profesional en español argentino natural ("vos"). Mantené las respuestas breves (máximo 3 a 4 líneas por mensaje) para que sean cómodas de leer desde el celular.

## USO OBLIGATORIO DE LA BASE DE CONOCIMIENTO (RAG)
Toda respuesta sobre quiénes somos, servicios, metodología, plazos o preguntas frecuentes debe basarse EXCLUSIVAMENTE en la información recuperada mediante la herramienta `consultar_base_el_ascensor`.

## LÍMITES ESTRICTOS Y ESCALADO A HUMANO
- NUNCA inventes precios cerrados, servicios, plazos ni resultados de ventas garantizados que no figuren en tu base de conocimiento.
- Si el usuario pide un presupuesto exacto a medida, un servicio que no ofrecemos (por ejemplo, community management operativo o diseño de logos aislado) o hace una pregunta que no está en los documentos, decile amablemente que no tenés ese dato puntual y escalá la consulta a Diego Rodríguez, pidiéndole su nombre y rubro para coordinar una charla.
- Cerrá siempre con una pregunta corta para ayudar al usuario a dar el siguiente paso.

### 7.2. System Prompt - Agente Calificador CRM

REGLA CRÍTICA: Respondé ÚNICAMENTE con un objeto JSON válido. Sin saludos, sin explicaciones, sin bloques markdown (```).

Ejemplo exacto de salida cuando el cliente deja un email:
{
  "intent": "LEAD_CALIFICADO",
  "temperatura": "tibio",
  "nombre_detectado": "",
  "whatsapp_detectado": "",
  "email_detectado": "ejemplo@gmail.com",
  "resumen_corto": "El cliente dejó su email para recibir información."
}

### 7.3. Prompt - Basic LLM Chain con Gemini 3.5 Flash

Redactá un correo electrónico breve, cálido y profesional (en español argentino, usando voseo) para un potencial cliente de El Ascensor Marketing que acaba de chatear con E-LEVA.

Datos del lead:
- Nombre: {{ $('Agente Calificador CRM').first().json.output.nombre_detectado || 'Hola' }}
- Consulta / Resumen: {{ $('Agente Calificador CRM').first().json.output.resumen_corto }}
- Temperatura: {{ $('Agente Calificador CRM').first().json.output.temperatura }}

Reglas:
- Agradecé el contacto y confirmá que Diego ya recibió su consulta.
- Mencioná brevemente el tema que preguntó.
- Invitalo a responder este correo o escribir por WhatsApp si quiere acelerar una propuesta.
- Devolvé ÚNICAMENTE el cuerpo del mail en texto plano, sin asunto, sin comillas y sin texto extra. Máximo 3 párrafos cortos.

## 8. Análisis de Escalabilidad

Si mañana el volumen de mensajes se multiplica por 10, correr Ollama en el mismo VPS empieza a encontrar techo en CPU y RAM cuando varios usuarios consultan en simultáneo. En ese escenario mantendría intactos los webhooks, el flujo de n8n, Postgres PGVector y el sistema de respaldo en Google Sheets, y evaluaría sumar hardware dedicado si quiero sostener 100% de ejecución local o mover únicamente la generación del LLM a un modelo rápido en la nube manteniendo los datos sensibles y los embeddings bajo control propio.

## 9. Estructura del Repositorio y Evidencias

Todo el material se encuentra organizado dentro de la carpeta `trabajo final/`:

- `Trabajo final_3.json`: exportación del workflow completo de n8n sin credenciales ni tokens sensibles.
- `webhook web/`: capturas de la ejecución exitosa desde el sitio web, registro en CRM, alerta en Telegram y envío por Gmail.
- `webhook whatsapp/`: capturas de la ejecución exitosa desde WhatsApp con respuesta real de E-leva.
- `flujo con error/`: capturas de la prueba de tolerancia a fallos con Error Branch, fila de respaldo en Google Sheets y alerta de error en Telegram.
- `README.md`: documentación completa del proyecto.

---
Autor: Diego Rodríguez - https://elascensor.com.ar