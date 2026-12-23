# Astra, asistente con IA

Chat que explica temas de inteligencia artificial, agentes y redes neuronales. Es un proyecto de la materia Sistemas Inteligentes, en la Universidad Autónoma de Occidente (UAdeO).

**[Probar Astra en línea](https://astra-bujafzwyg5qlnhc84ay8cq.streamlit.app/)**

Si la página dice que la app está dormida, presiona "Yes, get this app back up!" y espera a que cargue.

## Qué hace

- Responde preguntas con la API de Gemini. Una instrucción de sistema define su tono y los temas de la materia.
- Recuerda la conversación, así que se le pueden hacer preguntas de seguimiento. El chat se guarda en `st.session_state`, porque Streamlit vuelve a ejecutar todo el archivo con cada mensaje.
- Tiene un botón para limpiar la conversación y empezar de cero.
- Para fechas y entregas, está configurada para pedir que se confirmen con la profesora.
- Si la API falla, muestra el error y la app sigue abierta.

## Tecnologías

- **Python**
- **Streamlit** para la interfaz del chat
- **API de Gemini** (SDK `google-genai`), con el modelo Gemini 3.8 Flash

## Cómo correrlo

1. Descarga el repositorio e instala las dependencias:

   ```bash
   pip install -r requirements.txt
   ```

2. Crea una clave de API en [Google AI Studio](https://aistudio.google.com/).

3. Crea el archivo `.streamlit/secrets.toml` y pon ahí tu clave:

   ```toml
   GEMINI_API_KEY = "tu_clave"
   ```

   Ese archivo está en `.gitignore`, para que la clave no se suba al repositorio.

4. Inicia la app:

   ```bash
   streamlit run app.py
   ```

## Limitaciones

- Las respuestas las genera un modelo de IA y pueden tener errores.
- La conversación no se guarda: se borra al recargar la página.
