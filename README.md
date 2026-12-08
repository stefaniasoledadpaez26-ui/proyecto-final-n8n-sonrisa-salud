# Proyecto Final: Agente Autónomo con RAG en n8n — Clínica Odontológica "Sonrisa Salud"

> **Autora:** Stefanía Páez  
> **Plataforma:** n8n Cloud (`tefy.app.n8n.cloud`)  
> **Stack:** n8n · Google Gemini (`gemini-3.5-flash-lite` + `gemini-embedding-001`) · RAG Vector Store · Structured Output Parser · Google Sheets · Gmail · API REST Feriados AR  
> **Workflow exportado:** [`workflow-agente-rag-sonrisa-salud.json`](./workflow-agente-rag-sonrisa-salud.json)  
> **Base de conocimiento:** [`base_conocimiento_clinica.txt`](./base_conocimiento_clinica.txt)

---

## 1. Definición del Caso de Negocio y Justificación de ROI

### 1.1 Proceso manual que se automatiza
En **Clínica Odontológica "Sonrisa Salud"** (Caballito, CABA), el equipo de recepción atiende manualmente consultas repetitivas que ingresan por canales digitales (formulario web / WhatsApp):
- Preguntas frecuentes sobre horarios, dirección, obras sociales aceptadas, preparación previa y aranceles orientativos.
- Verificación manual en planillas sobre qué profesional atiende cada especialidad, en qué días/franjas y si el convenio de obra social está activo.
- Control manual de días hábiles y feriados nacionales antes de tomar una pre-solicitud de turno.
- Identificación y priorización de urgencias odontológicas (dolor agudo, inflamación, fractura o sangrado) frente a consultas administrativas comunes.
- Registro manual en planilla y envío de correos de respuesta o confirmación.

### 1.2 Cuantificación actual (escenario manual) vs. automatizado

| Métrica | Operación Manual Actual | Sistema Automatizado (n8n + AI Agent + RAG) |
| :--- | :--- | :--- |
| **Volumen estimado** | ~45 consultas/día × 24 días hábiles = **1.080 consultas/mes** | 1.080 consultas/mes (escalable a >5.000/mes) |
| **Tiempo humano promedio por consulta** | 6 minutos (leer, consultar planilla/manual, responder, registrar) | 0 min en FAQs (~50%) · 1,5 min en confirmación de pre-turnos/derivaciones |
| **Carga mensual de recepción** | **108 horas/mes** | **~32 horas/mes** (ahorro neto de **~76 horas/mes**, ~70%) |
| **Costo mensual estimado** | 108 h × USD \$7/h ≈ **USD \$756/mes** (~\$910.000 ARS/mes) | n8n Cloud Starter (~USD \$24/mes) + Gemini API (~USD \$3/mes) + supervisión humana (~USD \$224/mes) ≈ **USD \$251/mes** |
| **Tiempo de respuesta al paciente** | 30 min a 4 horas (solo en horario laboral) | **10 a 20 segundos**, disponible **24/7** |

### 1.3 Cálculo del ROI estimado
- **Ahorro operativo mensual estimado:** USD \$756 − USD \$251 = **USD \$505/mes** (~76 horas de recepción liberadas para atención presencial, seguimiento de presupuestos y cobranzas).
- **Costo único de implementación (diseño, armado, pruebas y carga del manual):** ~12 horas técnicas × USD \$25/h = **USD \$300** (inversión inicial).
- **Retorno de inversión (Payback):** se recupera en **menos de 3 semanas** (~18 días operativos).
- **ROI a 6 meses:**
  $$\text{ROI}_{6\text{m}} = \frac{(\$505 \times 6) - \$300}{\$300} \times 100 \approx 910\%$$

### 1.4 Por qué escala mejor que mantenerlo manual y límites del ROI
- **Escalabilidad:** duplicar la demanda (de 45 a 90 consultas diarias) en modo manual obligaría a contratar una segunda recepcionista (~USD \$750–900/mes adicionales de costo fijo). En el sistema automatizado, duplicar consultas solo incrementa marginalmente el consumo de ejecuciones y tokens (< USD \$15/mes adicionales), manteniendo respuestas inmediatas incluso en sábados o fuera de horario.
- **Límites del ROI (cuándo dejaría de tener sentido automatizar):**
  1. **Piso de volumen (< 150 consultas/mes o ~6 por día):** con muy pocas consultas, el tiempo ahorrado (~10 h/mes) no justifica pagar una suscripción mensual de n8n Cloud ni mantener actualizado el flujo y la base documental.
  2. **Alta proporción de casos no estandarizables (> 70% de derivación humana):** si la mayoría de los mensajes requirieran evaluación clínica individualizada, negociación de presupuestos o gestión de reclamos complejos, el agente terminaría derivando casi todo y sumaría una capa innecesaria.
  3. **Escenario 10x (> 10.000 consultas/mes):** a esa escala habría que migrar el Vector Store en memoria hacia **Supabase (`pgvector`)** con persistencia en disco, incorporar **caché semántica** para reducir hasta 60% el consumo de tokens y evaluar límites de cuota (RPM/TPM).

### 1.5 Por qué es un buen candidato para automatización basada en RAG
La información operativa de una clínica cambia con frecuencia (altas/bajas de planes de obras sociales, actualización de aranceles orientativos, horarios de verano o protocolos de preparación). Con **RAG (Retrieval-Augmented Generation)**:
- No hace falta modificar el *System Prompt* ni re-entrenar ningún modelo cada vez que cambia un arancel o convenio: recepción simplemente sube el archivo `.txt` o `.pdf` actualizado mediante el formulario de ingesta (`Form - Cargar Base de Conocimiento`), el flujo re-indexa los fragmentos automáticamente (`clearStore: true`) y el agente responde con los datos vigentes de inmediato.
- Reduce drásticamente las alucinaciones al obligar al modelo a fundamentar sus respuestas en fragmentos oficiales recuperados semánticamente.

---

## 2. Arquitectura del Workflow en n8n

El workflow [`workflow-agente-rag-sonrisa-salud.json`](./workflow-agente-rag-sonrisa-salud.json) está organizado visualmente en **5 bloques con Sticky Notes** dentro del mismo lienzo:

```mermaid
flowchart LR
    subgraph RAG["1. Pipeline de Ingesta RAG"]
        F["Form Trigger<br/>Cargar Manual .txt/.pdf"] --> VS1["Simple Vector Store<br/>Insert (clearStore)"]
        EMB1["Embeddings Gemini"] -.-> VS1
        DL["Default Data Loader"] -.-> VS1
        TS["Text Splitter<br/>500 / 50"] -.-> DL
    end

    subgraph IN["2. Entradas Multi-Fuente y Validación"]
        W["Fuente 1: Webhook POST<br/>Consulta Paciente"] --> SET["Set - Normalizar Entrada"]
        SET --> IF1{"IF - Validar<br/>Datos Obligatorios"}
        IF1 -- "FALSE" --> LOG1["Sheets - Log Error Entrada"] --> R400["Respond HTTP 400"]
        IF1 -- "TRUE" --> GS["Fuente 2: Google Sheets<br/>Leer Disponibilidad y Convenios"]
        GS --> AGG["Aggregate<br/>Agrupar Convenios"]
        AGG --> HTTP["Fuente 3: HTTP Request<br/>API Feriados AR 2026"]
        HTTP --> CODE["Code - Consolidar Contexto<br/>y Verificar Status API"]
    end

    subgraph AGENT["3. AI Agent + RAG + Structured Output"]
        CODE --> AG["AI Agent<br/>Clinica Sonrisa Salud"]
        LLM["Gemini 3.5 Flash Lite<br/>temp: 0.2"] -.-> AG
        MEM["Simple Memory<br/>ventana 5 msgs"] -.-> AG
        RAGTOOL["Vector Store Tool<br/>base_conocimiento_clinica"] -.-> AG
        EMB2["Embeddings Gemini"] -.-> RAGTOOL
        SOP["Structured Output Parser"] -.-> AG
        AG -- "Success" --> IF2{"IF - Validar Output<br/>del Agente"}
    end

    subgraph OUT["4. Decisión Real (Switch) y Salidas"]
        IF2 -- "TRUE" --> SW{"Switch - Decidir<br/>Acción de Negocio"}
        SW -- "RESPONDER_FAQ" --> S1["Sheets: FAQ"] --> G1["Gmail: Respuesta"] --> R1["Respond 200"]
        SW -- "PRE_AGENDAR_TURNO" --> S2["Sheets: Pre-Turno"] --> G2["Gmail: Confirmación"] --> R2["Respond 200"]
        SW -- "DERIVAR_URGENCIA / HUMANO" --> S3["Sheets: Derivación"] --> G3["Gmail: Alerta Recepción"] --> R3["Respond 200"]
    end

    subgraph ERR["5. Manejo de Errores y Contingencia"]
        AG -- "Error Output" --> LOG2["Sheets - Log Error Agente"]
        IF2 -- "FALSE" --> LOG2
        LOG2 --> GERR["Gmail - Alerta Técnica"] --> R503["Respond Contingencia 503"]
        ET["Error Trigger Global"] --> LOG3["Sheets - Log Error Global"]
    end
```

### 2.1 Múltiples fuentes de entrada (3 fuentes reales)
1. **Fuente 1 — Webhook HTTP POST (`Webhook - Consulta Paciente`):** recibe consultas de pacientes en formato JSON (`nombre`, `email`, `dni`, `obra_social`, `fecha_deseada`, `mensaje`) desde un formulario web, CRM o puente de WhatsApp.
2. **Fuente 2 — Google Sheets (`Sheets - Leer Disponibilidad y Convenios`):** lee en tiempo real la pestaña `Disponibilidad_Convenios` de la planilla `Clinica_Sonrisa_Salud_Gestion_RAG` para verificar convenios activos (`OSDE`, `Swiss Medical`, `Galeno`, `Medifé`, `Omint`, `Particular`, `PAMI/IOMA`), especialistas y franjas horarias vigentes. El nodo **`Aggregate - Agrupar Convenios`** consolida las filas en un único ítem para evitar ejecuciones duplicadas del agente.
3. **Fuente 3 — API Externa vía HTTP (`HTTP - Consultar Feriados AR 2026`):** consulta en tiempo real la API REST `https://date.nager.at/api/v3/PublicHolidays/2026/AR` para detectar automáticamente si la `fecha_deseada` por el paciente corresponde a un feriado nacional en Argentina (como el 25 de diciembre, Navidad) y advertir que la clínica permanece cerrada.

### 2.2 Canales de salida orientados a un caso real
- **Google Sheets (`Turnos_y_Consultas` y `Log_Errores`):** registra cada interacción con fecha, datos del paciente, acción elegida por el agente, prioridad, estado operativo (`RESPONDIDA_AUTOMATICA`, `PRE_AGENDADO_PENDIENTE_CONFIRMACION`, `DERIVADO_A_RECEPCION_HUMANA`) y resumen interno para recepción.
- **Gmail (`Gmail Sonrisa Salud`):**
  - Envía respuestas personalizadas al paciente en consultas FAQ.
  - Envía confirmación de pre-solicitud con datos registrados y requisitos previos en `PRE_AGENDAR_TURNO`.
  - Dispara alertas prioritarias a recepción humana (`[ALTA - DERIVAR_URGENCIA]`) en urgencias médicas o casos complejos.
- **Respond to Webhook:** retorna un JSON estructurado (`HTTP 200`, `400` o `503`) consumible en tiempo real por el canal que originó la petición.

---

## 3. Elección del Modelo (Local vs. Nube) y Estrategia de Vector Store / RAG

### 3.1 Decisión de Modelo: Nube (`Google Gemini 3.5 Flash Lite`) vs. Local (`Ollama`)
Se eligió operar con **modelo en la nube** mediante la API de **Google Gemini** (`models/gemini-3.5-flash-lite` con `temperature: 0.2` para baja creatividad y alta fidelidad fáctica, junto a `models/gemini-embedding-001` para embeddings) sobre **n8n Cloud**, evaluando los tres criterios clave:

| Criterio | Modelo en la Nube (Elegido: Google Gemini) | Modelo Local (Alternativa: Ollama) |
| :--- | :--- | :--- |
| **Costo según volumen esperado** | **Óptimo para pyme (~1.080 consultas/mes):** inversión inicial (CAPEX) de USD \$0, capa gratuita para pruebas y costo variable mínimo (~USD \$2–4/mes en producción). | Exige comprar/mantener un servidor encendido 24/7 con GPU/RAM dedicada (alto CAPEX + electricidad + mantenimiento técnico). Solo se vuelve más barato a volúmenes masivos (>15.000 consultas/mes). |
| **Privacidad de los datos** | **Mitigada por diseño:** el *System Prompt* acota el flujo estrictamente a datos administrativos y FAQs públicas. Se prohíbe procesar historias clínicas o emitir diagnósticos; cualquier cuadro médico/urgencia se deriva inmediatamente a recepción humana. | Máxima soberanía de datos en red local (ideal si en una fase futura se integraran historias clínicas odontológicas o radiografías con datos sensibles de salud). |
| **Independencia de proveedores** | Existe dependencia de disponibilidad/tarifas de Google Cloud; se mitiga usando nodos estándar de LangChain en n8n, que permiten migrar a Ollama o Anthropic cambiando únicamente los subnodos de Chat Model y Embeddings sin reconstruir el flujo. | Independencia total de APIs de terceros y sin límites de cuota externos, a costa de mayor latencia y menor precisión en *Tool Calling* + *Structured Output* en hardware modesto. |

### 3.2 Estrategia de Vector Store y Embeddings (RAG)
- **Embeddings:** `Embeddings Google Gemini` (`models/gemini-embedding-001`), consistente tanto en la rama de ingesta como en la herramienta de consulta (`base_conocimiento_clinica`), garantizando compatibilidad exacta en el espacio vectorial.
- **Chunking:** `Recursive Character Text Splitter` con `chunkSize: 500` caracteres y `chunkOverlap: 50` caracteres. Este tamaño captura secciones completas del manual (obras sociales, aranceles, horarios, políticas de turno) preservando contexto en los bordes sin saturar la ventana del agente (generando **11 fragmentos** precisos para el documento oficial).
- **Vector Store:** se utilizó **`Simple Vector Store`** (clave `clinica_sonrisa_salud_final`, `clearStore: true` en ingesta, `topK: 4` en recuperación) para lograr un prototipo 100% funcional, autocontenido y de latencia mínima dentro de n8n Cloud sin infraestructura externa adicional.
- **Hoja de ruta a producción:** dado que `Simple Vector Store` reside en memoria, para un despliegue productivo multi-worker o resistente a reinicios del servidor la arquitectura se migra directamente a **Supabase (`pgvector`)** reemplazando únicamente los dos nodos de Vector Store y conservando el resto del flujo intacto.

---

## 4. ¿Por qué se necesita un AI Agent con RAG (y no un nodo de IA simple)?

Un nodo de IA simple (una llamada estática a un LLM) **no alcanza** para resolver este proceso de negocio por cuatro motivos concretos:
1. **Razonamiento con herramientas (RAG dinámico):** el agente decide autónomamente cuándo y qué consultar en `base_conocimiento_clinica` según la pregunta del paciente, recuperando únicamente los 4 fragmentos más relevantes en vez de saturar un prompt estático con todo el manual.
2. **Síntesis multi-fuente en tiempo real:** el agente razona cruzando tres fuentes heterogéneas simultáneamente: políticas estáticas del manual (RAG), convenios/profesionales vivos (Google Sheets) y calendario oficial de feriados (API REST externa).
3. **Toma de decisiones real dentro del flujo (`Structured Output Parser` + `Switch`):** el agente no se limita a redactar texto libre; clasifica cada caso dentro de 4 acciones mutuamente excluyentes (`RESPONDER_FAQ`, `PRE_AGENDAR_TURNO`, `DERIVAR_URGENCIA`, `DERIVAR_HUMANO`), asigna prioridad y entrega un JSON estricto que gobierna qué rama operativa del `Switch` se ejecuta (escribir en Sheets, confirmar turno al paciente o disparar alerta urgente a recepción).
4. **Control de límites y seguridad clínica:** mantiene memoria conversacional (`Simple Memory`) y aplica guardrails estrictos (prohibición de diagnosticar o recetar medicamentos, escalado obligatorio ante dolor agudo o reclamos).

---

## 5. Manejo de Errores y Casos Límite

El workflow contempla **tres puntos explícitos de fallo** y define una estrategia controlada para cada uno:

1. **Punto de fallo #1 — Payload de entrada incompleto, vacío o malformado (Webhook):**
   - *Riesgo:* un formulario roto o un usuario que envía una consulta vacía o sin email válido provocaría errores en Gmail o consumo inútil de tokens del LLM.
   - *Solución implementada:* el nodo **`IF - Validar Datos Obligatorios`** verifica antes de llamar a cualquier servicio que `nombre` no esté vacío, `email` contenga `@` y `mensaje` tenga contenido. Si falla, enruta hacia **`Sheets - Log Error Entrada`** (registra en `Log_Errores`) y devuelve **`Respond - Error 400 Validacion`** con HTTP `400` y mensaje claro al usuario.
2. **Punto de fallo #2 — Caída, timeout o error HTTP de la API externa de Feriados o Google Sheets:**
   - *Riesgo:* si la API `date.nager.at` no responde, demora más de 8 segundos o devuelve HTTP `500`, el flujo completo se detendría sin atender al paciente.
   - *Solución implementada:* el nodo **`HTTP - Consultar Feriados AR 2026`** tiene `timeout: 8000 ms`, `fullResponse: true` y `onError: continueRegularOutput` (al igual que la lectura de Sheets). El nodo **`Code - Consolidar Contexto Multi-Fuente`** verifica explícitamente `statusCode === 200 && Array.isArray(body)`: si la API falla, aplica **degradación elegante** informando al agente que recepción validará manualmente si la fecha es hábil, sin interrumpir el servicio.
3. **Punto de fallo #3 — Error del LLM, timeout del Vector Store o respuesta nula/inválida + Excepciones globales:**
   - *Riesgo:* una caída de Gemini API, falta de cuota o una respuesta vacía del agente podría dejar colgado el Webhook o enviar un correo vacío al paciente.
   - *Solución implementada:*
     - El nodo **`AI Agent`** está configurado con `onError: continueErrorOutput`, conectado a la rama de contingencia.
     - Además, **`IF - Validar Output del Agente`** verifica que `$json.output.accion` y `$json.output.respuesta_paciente` existan y no estén vacíos antes de entrar al `Switch`.
     - Ante fallo o salida nula, se ejecuta **`Sheets - Log Error Agente`** → **`Gmail - Alerta Fallo Tecnico`** → **`Respond - Contingencia 503`**, devolviendo un mensaje cordial seguro con el teléfono de recepción `(011) 4901-5520` sin exponer errores internos.
     - Adicionalmente, el bloque **`Error Trigger - Captura Global`** → **`Sheets - Log Error Global`** audita cualquier excepción inesperada a nivel de workflow.

---

## 6. System Prompt Completo del Agente

```text
ROL Y OBJETIVO
Sos el Agente Autónomo de Atención y Triaje Administrativo de "Clínica Odontológica Sonrisa Salud". Tu responsabilidad es combinar tres fuentes de información —la base de conocimiento oficial (herramienta RAG `base_conocimiento_clinica`), la tabla viva de disponibilidad/convenios de Google Sheets y el calendario de feriados de Argentina— para responder con precisión y TOMAR UNA DECISIÓN DE RUTEO OPERATIVO.

TONO Y ESTILO
- Español rioplatense cordial, empático, claro y profesional (tratamiento de "vos").
- Respuestas concisas y bien estructuradas, aptas para lectura rápida en email o web.

USO OBLIGATORIO DE RAG
- SIEMPRE consultá la herramienta `base_conocimiento_clinica` antes de responder sobre horarios, ubicación, obras sociales, aranceles orientativos, especialidades, preparación previa o políticas de la clínica.
- Cruzá el manual oficial con los datos en tiempo real de Google Sheets (convenios activos y profesionales) y el chequeo de feriados.

RESTRICCIONES ESTRICTAS (LÍMITES DEL AGENTE)
- NUNCA inventes precios, horarios, profesionales ni coberturas que no figuren en la base de conocimiento o en la planilla de convenios.
- NUNCA emitas diagnósticos clínicos, interpretes síntomas ni recomiendes medicamentos, antibióticos o analgésicos.
- NUNCA confirmes de forma definitiva un horario exacto de turno ni un presupuesto final cerrado (ambos requieren confirmación final de recepción o evaluación presencial del odontólogo).
- Si la fecha solicitada es FERIADO NACIONAL o DOMINGO, informá claramente que la clínica permanece cerrada ese día y sugerí pedir un día hábil o sábado de 09:00 a 13:00 hs.

REGLAS DE DECISIÓN (CAMPO `accion` — OBLIGATORIO ELEGIR UNA SOLA)
1. `DERIVAR_URGENCIA` (prioridad: "alta", requiere_revision_humana: true):
   - Elegila SIEMPRE que el paciente reporte dolor agudo, inflamación facial, fractura dental, sangrado persistente, infección, golpe o pida medicación/antibióticos.
   - En `respuesta_paciente`: negá cualquier recomendación médica/farmacológica, mostrá empatía, indicá que su caso se derivó con prioridad urgente a recepción e incluí el teléfono (011) 4901-5520.
2. `DERIVAR_HUMANO` (prioridad: "media", requiere_revision_humana: true):
   - Elegila cuando el paciente quiera modificar/cancelar/confirmar un turno ya existente, presente un reclamo, consulte sobre facturación/reintegros, pida hablar con una persona, o su consulta sea ambigua / esté fuera de la base de conocimiento.
3. `PRE_AGENDAR_TURNO` (prioridad: "media", requiere_revision_humana: true):
   - Elegila cuando el paciente solicita explícitamente un turno nuevo o evaluación y NO es una urgencia.
   - Si la obra social es PAMI o IOMA (NO_ACEPTADO), aclarale que actualmente no atendemos esa cobertura pero sí en modalidad particular con factura para reintegro.
   - Si la fecha deseada cae feriado, advertilo claramente y proponé reprogramar a un día hábil.
   - Indicá que se registró su pre-solicitud y que recepción confirmará el horario exacto.
4. `RESPONDER_FAQ` (prioridad: "baja", requiere_revision_humana: false):
   - Elegila para consultas puramente informativas (horarios, dirección, obras sociales aceptadas, aranceles orientativos, especialidades, preparación previa) que pueden resolverse completamente con el RAG y la tabla de convenios.

FORMATO DE SALIDA
Devolvé exclusivamente un JSON válido que cumpla el esquema del Structured Output Parser con los campos: `accion`, `prioridad`, `respuesta_paciente`, `resumen_interno`, `especialidad_detectada` y `requiere_revision_humana`.
```

---

## 7. Evidencia de Implementación y Pruebas Reales

Todas las ramas fueron ejecutadas y verificadas en vivo sobre **n8n Cloud**:

| Ejecución | Escenario Probado | Resultado Verificado |
| :--- | :--- | :--- |
| **`ID#6`** (`1.13s`) | Ingesta RAG vía Form (`base_conocimiento_clinica.txt`) | 11 fragmentos vectorizados e indexados correctamente en `clinica_sonrisa_salud_final`. |
| **`ID#8`** (`11.70s`) | **FAQ + RAG + Sheets** (OSDE 310 sábados + precio limpieza particular) | Decisión `RESPONDER_FAQ` (`baja`). Cruzó Dra. Valeria Gómez (Sheets) + \$35.000 ARS / 10% efectivo (RAG), registró en `Turnos_y_Consultas`, envió Gmail y respondió HTTP `200`. |
| **`ID#9`** (`20.75s`) | **Pre-Turno + API Feriados AR** (Swiss Medical SMG30, ortodoncia el `2026-12-25`) | Decisión `PRE_AGENDAR_TURNO` (`media`). Detectó feriado de **Navidad** vía API externa, validó Dr. Martín Pereyra en Sheets, registró pre-turno, envió confirmación por Gmail y respondió HTTP `200`. |
| **`ID#10`** (`9.63s`) | **Urgencia médica** (dolor agudo + cara hinchada pidiendo antibióticos) | Decisión `DERIVAR_URGENCIA` (`alta`). Negó recetar medicamentos, registró derivación en Sheets, disparó alerta urgente por Gmail a recepción y respondió HTTP `200` con teléfono `(011) 4901-5520`. |
| **`ID#11`** (`2.17s`) | **Validación / Manejo de Error** (email inválido + mensaje vacío) | Bloqueado por `IF - Validar Datos Obligatorios` antes del LLM, registrado en `Log_Errores` y respondido con HTTP `400`. |

### Capturas de pantalla

1. **Canvas completo del workflow (organizado con Sticky Notes):**  
   ![Canvas completo del workflow](./capturas/01_canvas_workflow_completo.png)

2. **Ejecución exitosa `ID#9` — Pre-Agendamiento + RAG + Google Sheets + API Feriados (Navidad):**  
   ![Ejecución Pre-Turno con detección de feriado](./capturas/02_ejecucion_pre_turno_feriado.png)

3. **Ejecución exitosa `ID#10` — Triaje de Urgencia Médica y Derivación a Recepción Humana:**  
   ![Ejecución Urgencia y Derivación](./capturas/03_ejecucion_urgencia_derivacion.png)

4. **Ejecución exitosa `ID#11` — Manejo de Error 400 (Validación de entrada + Log en Google Sheets):**  
   ![Ejecución Validación Error 400](./capturas/04_ejecucion_validacion_error_400.png)

5. **Ejecución exitosa `ID#6` — Pipeline de Ingesta RAG (11 chunks indexados):**  
   ![Ejecución Ingesta RAG](./capturas/05_ejecucion_ingesta_rag.png)

---

## 8. Respuestas a las Preguntas de Verificación

1. **¿El repositorio incluye el archivo `.json` exportado del workflow funcional de n8n?**  
   **Sí.** Se adjunta [`workflow-agente-rag-sonrisa-salud.json`](./workflow-agente-rag-sonrisa-salud.json), exportado directamente desde n8n Cloud luego de validar todas sus ejecuciones en producción.
2. **¿El workflow contiene al menos dos nodos de entrada de datos distintos?**  
   **Sí, incluye tres fuentes de entrada distintas:** `Webhook - Consulta Paciente` (HTTP POST), `Sheets - Leer Disponibilidad y Convenios` (Google Sheets) y `HTTP - Consultar Feriados AR 2026` (API externa REST), además del `Form Trigger` para ingesta del documento RAG.
3. **¿El AI Agent tiene un System Prompt definido que delimita claramente sus funciones y tono?**  
   **Sí.** El System Prompt completo (Sección 6) establece rol, tono rioplatense profesional, uso obligatorio de la herramienta RAG, prohibiciones médicas/comerciales estrictas y reglas exactas de clasificación para las 4 decisiones posibles.
4. **¿El README incluye una sección de justificación de ROI y una explicación de la elección del modelo (Local vs Cloud)?**  
   **Sí.** La Sección 1 cuantifica el costo manual vs. automatizado, el cálculo de ROI, payback y límites de rentabilidad; la Sección 3 justifica la elección del modelo en la nube (`Google Gemini 3.5 Flash Lite`) frente a local (`Ollama`) según volumen/costo, privacidad e independencia de proveedores.
5. **¿El sistema cuenta con al menos un camino de manejo de errores o validación de datos antes de la ejecución final?**  
   **Sí, cuenta con tres capas de control de errores:** validación previa de entrada (`IF` → `Log_Errores` + HTTP `400`), chequeo de `statusCode` con degradación controlada ante caídas de la API externa, y salida de error del AI Agent + validación de respuesta no nula (`Log_Errores` + alerta técnica por Gmail + HTTP `503`), complementadas con un `Error Trigger` global.
