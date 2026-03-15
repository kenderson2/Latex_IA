# LaTeX Converter AI 🤖📄

![Flask](https://img.shields.io/badge/Flask-3.1.0-green)
![Gemini Vision API](https://img.shields.io/badge/Gemini_Vision_API-Enabled-yellow)
![License](https://img.shields.io/badge/License-MIT-purple)

Una aplicación web que utiliza la inteligencia artificial de Google (Gemini Vision API) para convertir imágenes y archivos PDF de documentos matemáticos, científicos o de texto directamente en código LaTeX compilable y estructurado.

## 🚀 Características principales

- **Extracción Inteligente:** Convierte imágenes (PNG, JPG, etc.) y PDFs a código LaTeX con alta precisión matemática.
- **Soporte Multi-Página:** Procesa PDFs de varias páginas uniéndolos en un único documento LaTeX continuo.
- **Manejo de Plantillas (Preámbulos):** Analiza tu plantilla LaTeX e instruye a la IA para que adapte el contenido a tus entornos personalizados (como `\begin{teo}`, `\begin{ejem}`, comandos personlizados, etc.).
- **Correcciones Automáticas:** Detecta y reporta posibles errores de tipeo o matemáticos que pudieran existir en la imagen/PDF original.
- **Interfaz Moderna y Sencilla:** Carga de archivos arrastrando y soltando, y soporte para pegar imágenes directamente desde el portapapeles.

## ⚙️ Tecnologías Utilizadas

- **Backend:** Python 3 con Flask
- **Frontend:** HTML5, CSS3, JavaScript (Vanilla)
- **Inteligencia Artificial:** Google Generative AI (Modelo `gemini-2.5-flash`)
- **Procesadores de Documentos:** PyMuPDF (`fitz`) para PDFs, y Pillow para manejo de imágenes.

## 🛠️ Instalación y Uso (Local)

1. **Clona o descarga este repositorio** en tu computadora.
2. **Abre una terminal** en la carpeta del proyecto.
3. **Crea y activa un entorno virtual** (opcional pero recomendado):
   ```bash
   python -m venv venv
   # En Windows:
   venv\Scripts\activate
   # En macOS/Linux:
   source venv/bin/activate
   ```
4. **Instala las dependencias necesarias:**
   ```bash
   pip install -r requirements.txt
   ```
5. **Ejecuta la aplicación:**
   ```bash
   python app.py
   ```
6. **Abre tu navegador** e ingresa a `http://localhost:5000`

> **🔑 Importante:** La aplicación requiere una **API Key** de Google Gemini (totalmente gratuita en [Google AI Studio](https://aistudio.google.com/)). La API Key se configura de manera segura directamente en la interfaz web, no en el código.

## ☁️ Despliegue en Producción (Render)

El proyecto incluye las configuraciones necesarias (`Procfile` y `gunicorn` en los requerimientos) para ser desplegado gratuitamente en **Render**. 

1. Sube tu carpeta del proyecto a un repositorio en **GitHub**.
2. Ingresa a [Render](https://render.com/) y crea un nuevo **Web Service**.
3. Conecta tu repositorio de GitHub.
4. Completa la configuración básica:
   - **Environment:** `Python 3`
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `gunicorn app:app`
5. ¡Listo! Tendrás tu aplicación corriendo las 24 horas en internet de forma gratuita.

## 📁 Estructura del Proyecto

```text
ltex/
├── app.py                  # Backend central que procesa los archivos y llama a Gemini
├── requirements.txt        # Manejador de librerías y dependencias de Python
├── Procfile                # Archivo para levantar el servidor Gunicorn en producción
└── static/                 # Archivos servidos para el frontend
    ├── index.html          # Interfaz principal
    ├── style.css           # Estilos y diseño visual
    └── app.js              # Lógica del cliente, manejo de UI y peticiones Fetch
```
