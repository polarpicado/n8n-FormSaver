# n8n-FormSaver 📩

Un workflow en [n8n](https://n8n.io) para recibir datos de un formulario web mediante un **Webhook** y guardarlos en **Google Sheets**, sin necesidad de bases de datos adicionales.

## 🚀 Características
- Recibe datos de cualquier formulario HTML (POST).
- Almacena los datos en Google Sheets.
- Simple, ligero y reutilizable.

## 📂 Archivos
- `/workflows/form-saver.json` → Export del workflow de n8n.
- `/docs/form-example.html` → Formulario de ejemplo que envía datos al webhook.
- `/docs/screenshots/` → Capturas de n8n y Google Sheets.

## ⚡ Uso
1. Importa `form-saver.json` en n8n.
2. Configura el nodo de Google Sheets con tus credenciales.
3. Copia la URL del Webhook.
4. Modifica `form-example.html` reemplazando `http://localhost:5678/webhook/xxxxxx` con tu URL.
5. Abre el HTML en tu navegador y envía datos 🎉.
