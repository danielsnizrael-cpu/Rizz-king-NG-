
import os
import random
import asyncio
from datetime import date

import httpx
from fastapi import FastAPI, Request, HTTPException
from google import genai
from google.genai import types

app = FastAPI(title="Rizz King")

TELEGRAM_BOT_TOKEN = os.getenv("TELEGRAM_BOT_TOKEN", "").strip()
GEMINI_API_KEY = os.getenv("GEMINI_API_KEY", "").strip()
WEBHOOK_SECRET = os.getenv("WEBHOOK_SECRET", "").strip()
RENDER_EXTERNAL_URL = os.getenv("RENDER_EXTERNAL_URL", "").strip()

MODEL = os.getenv("GEMINI_MODEL", "gemini-2.5-flash")

if not TELEGRAM_BOT_TOKEN or not GEMINI_API_KEY:
    raise RuntimeError("Missing required environment variables")

gemini = genai.Client(api_key=GEMINI_API_KEY)

TELEGRAM_API = f"https://api.telegram.org/bot{TELEGRAM_BOT_TOKEN}"

user_modes = {}

challenges = [
    "Give someone a compliment without sounding obvious.",
    "Create a smooth reply to a simple hello.",
    "Make someone laugh using just one sentence.",
    "Send a confident but respectful opening line.",
    "Turn a boring conversation into an interesting one.",
    "Create a clever reply to 'I miss you'.",
    "Make a simple goodnight message unforgettable."
]


async def telegram(method, data=None):
    async with httpx.AsyncClient(timeout=40) as client:
        response = await client.post(
            f"{TELEGRAM_API}/{method}",
            json=data or {}
        )
        response.raise_for_status()
        return response.json()


async def send_message(chat_id, message):
    await telegram("sendMessage", {
        "chat_id": chat_id,
        "text": message
    })


def get_mode(user_id):
    return user_modes.get(user_id, "normal")


async def ask_gemini(prompt, audio=None, mime_type=None):
    if audio:
        contents = [
            prompt,
            types.Part.from_bytes(
                data=audio,
                mime_type=mime_type or "audio/ogg"
            )
        ]
    else:
        contents = prompt

    def generate():
        return gemini.models.generate_content(
            model=MODEL,
            contents=contents
        )

    result = await asyncio.to_thread(generate)
    return result.text or "I couldn't generate a response. Try again."


def format_answers(text):
    return "👑 RIZZ KING\n\n" + text.strip() + "\n\n— Your wingman."


async def handle_text(chat_id, user_id, message):
    mode = get_mode(user_id)

    prompt = f"""
You are RIZZ KING, a clever conversation assistant.

User mode: {mode}

Give exactly THREE different answers.
Label them Answer 1, Answer 2 and Answer 3.

Rules:
- Be confident, creative and natural.
- No Nigerian Pidgin.
- Keep responses respectful.
- Never make responses sexually explicit.
- In nonchalant mode, sound calm and effortlessly confident.

User's request:
{message}
"""

    answer = await ask_gemini(prompt)
    await send_message(chat_id, format_answers(answer))


async def handle_voice(chat_id, user_id, voice):
    file_info = await telegram("getFile", {
        "file_id": voice["file_id"]
    })

    file_path = file_info["result"]["file_path"]

    async with httpx.AsyncClient(timeout=60) as client:
        response = await client.get(
            f"https://api.telegram.org/file/bot{TELEGRAM_BOT_TOKEN}/{file_path}"
        )
        response.raise_for_status()
        audio_data = response.content

    prompt = f"""
Listen to this voice note and understand it.

You are RIZZ KING.
Suggest exactly THREE different replies.
Label them Answer 1, Answer 2 and Answer 3.

Mode: {get_mode(user_id)}

Be natural, respectful and helpful.
Do not use Nigerian Pidgin.
Do not invent details.
"""

    answer = await ask_gemini(
        prompt,
        audio=audio_data,
        mime_type=voice.get("mime_type", "audio/ogg")
    )

    await send_message(chat_id, format_answers(answer))


async def handle_update(update):
    message = update.get("message")

    if not message:
        return

    chat_id = message["chat"]["id"]
    user_id = str(message["from"]["id"])
    text = (message.get("text") or "").strip()

    if text.startswith("/start"):
        await send_message(
            chat_id,
            "👑 WELCOME TO RIZZ KING!\n\n"
            "Your personal AI wingman is ready.\n\n"
            "Send a message or voice note for THREE possible replies.\n\n"
            "COMMANDS:\n"
            "/help\n"
            "/nonchalant\n"
            "/normal\n"
            "/random\n"
            "/challenge\n\n"
            "Let's cook! 🔥"
        )
        return

    if text.startswith("/help"):
        await send_message(
            chat_id,
            "👑 RIZZ KING COMMANDS\n\n"
            "/start - Start bot\n"
            "/help - Show commands\n"
            "/nonchalant - Activate Nonchalant Mode\n"
            "/normal - Normal Mode\n"
            "/random - Random Rizz\n"
            "/challenge - Daily Challenge"
        )
        return

    if text.startswith("/nonchalant"):
        user_modes[user_id] = "nonchalant"
        await send_message(
            chat_id,
            "😎 NONCHALANT MODE ACTIVATED!\n\n"
            "Calm. Confident. Unbothered."
        )
        return

    if text.startswith("/normal"):
        user_modes[user_id] = "normal"
        await send_message(
            chat_id,
            "👑 NORMAL MODE ACTIVATED!"
        )
        return

    if text.startswith("/random"):
        styles = [
            "smooth and charming",
            "funny and playful",
            "confident and clever",
            "subtle and mysterious",
            "sweet and respectful"
        ]

        style = random.choice(styles)

        prompt = f"""
Generate exactly THREE original conversation-opening lines.

Style: {style}

Label Answer 1, Answer 2 and Answer 3.
Keep each line short, natural and respectful.
No Nigerian Pidgin.
"""

        answer = await ask_gemini(prompt)
        await send_message(chat_id, format_answers(answer))
        return

    if text.startswith("/challenge"):
        day_number = date.today().timetuple().tm_yday
        challenge = challenges[day_number % len(challenges)]

        await send_message(
            chat_id,
            "🔥 RIZZ KING DAILY CHALLENGE\n\n"
            + challenge
            + "\n\nComplete today's challenge!"
        )
        return

    if message.get("voice"):
        await send_message(
            chat_id,
            "🎧 Listening to your voice note..."
        )

        try:
            await handle_voice(
                chat_id,
                user_id,
                message["voice"]
            )
        except Exception:
            await send_message(
                chat_id,
                "I couldn't process that voice note. Please try again."
            )
        return

    if text:
        try:
            await handle_text(chat_id, user_id, text)
        except Exception:
            await send_message(
                chat_id,
                "Something went wrong. Please try again."
            )


@app.get("/")
async def home():
    return {
        "bot": "Rizz King",
        "status": "online",
        "version": "1.0"
    }


@app.get("/health")
async def health():
    return {"status": "healthy"}


@app.post("/telegram/webhook")
async def webhook(request: Request):
    if WEBHOOK_SECRET:
        supplied = request.headers.get(
            "X-Telegram-Bot-Api-Secret-Token", ""
        )

        if supplied != WEBHOOK_SECRET:
            raise HTTPException(
                status_code=403,
                detail="Invalid webhook secret"
            )

    update = await request.json()
    asyncio.create_task(handle_update(update))

    return {"ok": True}


@app.on_event("startup")
async def startup():
    if RENDER_EXTERNAL_URL:
        webhook_url = (
            RENDER_EXTERNAL_URL.rstrip("/")
            + "/telegram/webhook"
        )

        data = {"url": webhook_url}

        if WEBHOOK_SECRET:
            data["secret_token"] = WEBHOOK_SECRET

        await telegram("setWebhook", data)

        
