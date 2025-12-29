# 🛡️ Agente de Ciberseguridad Automatizado con IA (Llama 4 Maverick + n8n)

![Status](https://img.shields.io/badge/Status-Activo-success?style=for-the-badge)
![AI Engine](https://img.shields.io/badge/AI-Llama%204%20Maverick-blue?style=for-the-badge)
![Provider](https://img.shields.io/badge/Provider-Groq-orange?style=for-the-badge)
![Orchestrator](https://img.shields.io/badge/n8n-Workflow-orange?style=for-the-badge)

## 📋 Descripción General

Este proyecto es un **Agente de Inteligencia de Amenazas (Threat Intelligence Agent)** completamente automatizado. Su objetivo es eliminar el proceso manual de investigación de URLs sospechosas mediante la orquestación de un pipeline de datos que ingesta, enriquece y analiza información utilizando Inteligencia Artificial Generativa.

El sistema transforma lo que normalmente sería una tarea de varios minutos de investigación manual en un proceso instantáneo, entregando un reporte ejecutivo generado por IA directamente en la bandeja de entrada de tu correo.

---

## ⚙️ Arquitectura del Flujo (Pipeline)

El proyecto utiliza **n8n** como orquestador para ejecutar el siguiente flujo ETL (Extract, Transform, Load):

1.  **Ingesta (Trigger):** El flujo se inicia al recibir una URL sospechosa a través de un Formulario.
2.  **Enriquecimiento de Datos (API Integration):** Se conecta automáticamente a la API de **AlienVault OTX** para extraer datos crudos de reputación, "pulsos" de seguridad y asociaciones de malware.
3.  **Análisis Cognitivo (AI Transformation):** Envía el JSON crudo al nodo de **Groq**, el cual ejecuta el modelo de lenguaje **Meta Llama 4 Maverick**. Utilizando técnicas de Prompt Engineering, la IA actúa como un Analista de Seguridad Senior para interpretar los datos, descartar falsos positivos y evaluar la peligrosidad.
4.  **Reporte y Entrega (Load):** La IA redacta un resumen ejecutivo legible para humanos y el sistema lo envía automáticamente por correo electrónico al equipo de seguridad.

### 🖼️ Diagrama del Workflow
Aquí puedes ver cómo está estructurado el flujo dentro de n8n:

![Workflow n8n](./Assets/n8n_diagram.jpg)

---

## 🚀 Características Clave

* **Automatización OSINT:** Recolección de inteligencia de fuentes abiertas (Open Source Intelligence) sin intervención humana.
* **Procesamiento con LLMs:** Uso de Modelos de Lenguaje Grande (Llama 4 Maverick) para transformar datos técnicos crudos (JSON) en narrativas de negocio comprensibles.
* **Integración de APIs:** Conexión robusta entre servicios dispares (Threat Intelligence feeds y Generación de Texto).
* **Escalabilidad:** Diseñado en n8n para ser fácilmente modificable o escalable a otras fuentes de datos (ej: VirusTotal).

---

## 🛠️ Stack Tecnológico

* **Orquestador:** n8n (Workflow Automation).
* **Fuente de Datos:** AlienVault OTX API.
* **Motor de IA:** Meta Llama 4 Maverick (ejecutado vía Groq).
* **Salida:** SMTP / Servicio de Email (Gmail/Outlook/SendGrid).

---

## 📦 Cómo Usar este Proyecto

### 1. Importar el Flujo
* Descarga el archivo `.json` que se encuentra en la carpeta `workflows/` de este repositorio.
* En tu instancia de n8n, ve a **"Workflows"** -> **"Import from File"**.

### 2. Configurar Credenciales
* Agrega tu **API Key de AlienVault** en el nodo HTTP Request.
* Agrega tu **API Key del proveedor de LLM** (ej: Groq, HuggingFace, OpenAI) en el nodo de IA.
* Configura tus credenciales **SMTP** para el envío de correos (ej: API de Gmail).

### 3. Ejecutar
* Activa el flujo (Activate Workflow).
* Ingresa una URL de prueba a través del Formulario para recibir tu reporte de inteligencia.

---

## 📄 Ejemplo de Resultado

A continuación, un ejemplo del reporte ejecutivo que llega directamente al correo electrónico tras analizar una amenaza:

![Reporte de Inteligencia por Correo](./Assets/ejemplo_mail.jpg)

---
**Autor:** Francisco Javier Hillebrand
[LinkedIn](https://www.linkedin.com/in/francisco-javier-hillebrand) | [Portafolio](Tu_Link_Aquí)
