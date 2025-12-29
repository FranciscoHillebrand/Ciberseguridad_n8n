🛡️ Agente de Ciberinteligencia Automatizado con IA (Llama 3 + n8n)

📋 Descripción General

Este proyecto es un Agente de Inteligencia de Amenazas (Threat Intelligence Agent) completamente automatizado. Su objetivo es eliminar el proceso manual de investigación de URLs sospechosas mediante la orquestación de un pipeline de datos que ingesta, enriquece y analiza información utilizando Inteligencia Artificial Generativa.

El sistema transforma lo que normalmente sería una tarea de 15 minutos de investigación manual en un proceso instantáneo, entregando un reporte ejecutivo generado por IA directamente en la bandeja de entrada.

⚙️ Arquitectura del Flujo (Pipeline)

El proyecto utiliza n8n como orquestador para ejecutar el siguiente flujo ETL (Extract, Transform, Load):

Ingesta (Trigger): El flujo se inicia al recibir una URL sospechosa a través de un Webhook o Formulario.

Enriquecimiento de Datos (API Integration): Se conecta automáticamente a la API de AlienVault OTX para extraer datos crudos de reputación, "pulsos" de seguridad y asociaciones de malware.

Análisis Cognitivo (AI Transformation): Envía el JSON crudo a Meta Llama 3 (a través de API). Utilizando técnicas de Prompt Engineering, la IA actúa como un Analista de Seguridad Senior para interpretar los datos, descartar falsos positivos y evaluar la peligrosidad.

Reporte y Entrega (Load): La IA redacta un resumen ejecutivo legible para humanos y el sistema lo envía automáticamente por correo electrónico al equipo de seguridad.

🚀 Características Clave

Automatización OSINT: Recolección de inteligencia de fuentes abiertas (Open Source Intelligence) sin intervención humana.

Procesamiento con LLMs: Uso de Modelos de Lenguaje Grande (Llama 3) para transformar datos técnicos crudos (JSON) en narrativas de negocio comprensibles.

Integración de APIs: Conexión robusta entre servicios dispares (Threat Intelligence feeds y Generación de Texto).

Escalabilidad: Diseñado en n8n para ser fácilmente modificable o escalable a otras fuentes de datos (ej: VirusTotal).

🛠️ Stack Tecnológico

Orquestador: n8n (Workflow Automation).

Fuente de Datos: AlienVault OTX API.

Motor de IA: Meta Llama 3 (70B Instruct).

Salida: SMTP / Servicio de Email.

📦 Cómo Usar este Proyecto

Importar el Flujo:

Descarga el archivo .json que se encuentra en la carpeta workflows/.

En tu instancia de n8n, ve a "Workflows" -> "Import from File".

Configurar Credenciales:

Agrega tu API Key de AlienVault en el nodo HTTP Request.

Agrega tu API Key del proveedor de LLM (ej: Groq, HuggingFace, OpenAI) en el nodo de IA.

Configura tus credenciales SMTP para el envío de correos.

Ejecutar:

Activa el flujo e ingresa una URL de prueba para recibir tu reporte de inteligencia.

📄 Ejemplo de Resultado
