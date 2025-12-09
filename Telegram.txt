import os
import json
import asyncio
from telegram import Update
from telegram.ext import ApplicationBuilder, ContextTypes, CommandHandler, MessageHandler, filters
import google.generativeai as genai

# --- TUS LLAVES ---
# 1. La de Google (AIza...)
GOOGLE_API_KEY = "AIzaSyDZkPYTJ5jmxgLpbibbbJD68F1x6sVm7r8"
# 2. La de Telegram (que te dio BotFather)
TELEGRAM_TOKEN = "8571092860:AAG6gykJ5zvA9Lp_1LN0ayylOz_UiSzjxLE"

# --- CONFIGURACIÓN DE GEMINI ---
genai.configure(api_key=GOOGLE_API_KEY)
modelo = genai.GenerativeModel('models/gemini-flash-latest')

# --- SISTEMA DE MEMORIA INTELIGENTE ---
# Ahora guardaremos un archivo diferente para cada persona que hable con el bot
def obtener_historial(user_id):
    archivo = f"memoria_{user_id}.json"
    if os.path.exists(archivo):
        with open(archivo, "r", encoding="utf-8") as f:
            try:
                datos = json.load(f)
                # Convertimos el JSON simple de vuelta al formato que le gusta a Google
                historial_formateado = []
                for msj in datos:
                    historial_formateado.append({
                        "role": msj["role"],
                        "parts": [msj["parts"]]
                    })
                return historial_formateado
            except:
                return []
    return []

def guardar_mensaje(user_id, rol, texto):
    archivo = f"memoria_{user_id}.json"
    
    # 1. Cargamos lo que ya existe (en formato simple)
    datos = []
    if os.path.exists(archivo):
        with open(archivo, "r", encoding="utf-8") as f:
            try:
                datos = json.load(f)
            except:
                datos = []
    
    # 2. Agregamos lo nuevo
    datos.append({"role": rol, "parts": texto})
    
    # 3. Guardamos
    with open(archivo, "w", encoding="utf-8") as f:
        json.dump(datos, f, indent=4)

# --- EL CEREBRO DEL BOT (Eventos) ---

# Cuando alguien inicia el bot con /start
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("¡Hola! Soy tu IA personal. Escríbeme lo que quieras y lo recordaré. 🧠")

# Cuando llega un mensaje de texto
async def manejar_mensaje(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    usuario = update.message.text
    nombre = update.effective_user.first_name

    print(f"Mensaje recibido de {nombre}: {usuario}")

    # 1. Leemos la memoria de ESTE usuario específico
    historial_previo = obtener_historial(user_id)

    # 2. Iniciamos el chat con Google cargando esa memoria
    # (Le decimos a la IA que se comporte como amigo)
    chat = modelo.start_chat(history=historial_previo)
    
    # Mensaje de sistema invisible para darle personalidad si es el inicio
    if len(historial_previo) == 0:
        # Truco: Enviamos un mensaje "fake" para setear personalidad sin guardarlo
        await update.message.reply_chat_action("typing") # Efecto "escribiendo..."

    try:
        # 3. Enviamos el mensaje a Google
        # Simulamos que está escribiendo...
        await update.message.reply_chat_action("typing")
        
        respuesta = chat.send_message(usuario)
        texto_respuesta = respuesta.text

        # 4. Respondemos en Telegram
        await update.message.reply_text(texto_respuesta)

        # 5. Guardamos ambos mensajes en el disco duro
        guardar_mensaje(user_id, "user", usuario)
        guardar_mensaje(user_id, "model", texto_respuesta)

    except Exception as e:
        print(f"Error: {e}")
        await update.message.reply_text("Ups, me mareé. Intenta de nuevo.")

# --- ARRANQUE ---
if __name__ == '__main__':
    print("🤖 EL BOT ESTÁ ESCUCHANDO...")
    app = ApplicationBuilder().token(TELEGRAM_TOKEN).build()
    
    # Conectamos las funciones
    app.add_handler(CommandHandler("start", start))
    app.add_handler(MessageHandler(filters.TEXT & (~filters.COMMAND), manejar_mensaje))
    
    # Ejecutar por siempre
    app.run_polling()