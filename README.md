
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

if not TELEGRAM_BOT_TOKEN:
    raise RuntimeError("Missing TELEGRAM_BOT_TOKEN")

if not GEMINI_API_KEY:
    raise RuntimeError("Missing GEMINI_API_KEY")

gemini = genai.Client(api_key=GEMINI_API_KEY)

TELEGRAM_API = (
    f"https://api.telegram.org/bot{TELEGRAM_BOT_TOKEN}"
)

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
    return (
        "👑 RIZZ KING\n\n"
        + text.strip()
        + "\n\n— Your wingman, Rizz King."
    )


async def handle_text(chat_id, user_id, message):
    mode = get_mode(user_id)

    prompt = f"""
You are RIZZ KING, a clever and entertaining
conversation and reply assistant.

Your personality:
- Confident
- Creative
- Funny when appropriate
- Smooth and respectful
- Natural, never robotic

User mode: {mode}

IMPORTANT RULES:
1. Give exactly THREE different answers.
2. Label them Answer 1, Answer 2 and Answer 3.
3. Make each answer different.
4. Keep answers natural and easy to send.
5. Avoid Nigerian Pidgin.
6. Never make responses sexually explicit.
7. Match the user's situation and tone.
8. In nonchalant mode, sound calm, effortless
   and unbothered without being unnecessarily rude.

User's request:
{message}
"""

    answer = await ask_gemini(prompt)
    await send_message(chat_id, format_answers(answer))


async def handle_voice(chat_id, user_id, voice):
    file_id = voice.get("file_id")

    if not file_id:
        await send_message(chat_id, "I couldn't access that voice note.")
        return

    file_info = await telegram("getFile", {
        "file_id": file_id
    })

    file_path = file_info["result"]["file_path"]

    async with httpx.AsyncClient(timeout=60) as client:
        response = await client.get(
            f"https://api.telegram.org/file/bot"
            f"{TELEGRAM_BOT_TOKEN}/{file_path}"
        )
        response.raise_for_status()
        audio_data = response.content

    mode = get_mode(user_id)

    prompt = f"""
You are RIZZ KING.

Listen to the attached voice note and understand
what the speaker is saying.

Suggest exactly THREE possible replies.

User mode: {mode}

Rules:
- Label the replies Answer 1, Answer 2 and Answer 3.
- Make each reply different.
- Keep them natural, respectful and useful.
- Do not use Nigerian Pidgin.
- Do not make up details that aren't in the voice note.
- In nonchalant mode, keep the replies calm and effortless.

Give the replies only.
"""

    mime_type = voice.get("mime_type", "audio/ogg")

    answer = await ask_gemini(
        prompt,
        audio=audio_data,
        mime_type=mime_type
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
            "Send me a message or voice note and "
            "I'll give you three possible replies.\n\n"
            "COMMANDS:\n"
            "/help - Show commands\n"
            "/nonchalant - Activate Nonchalant Mode\n"
            "/normal - Return to Normal Mode\n"
            "/random - Get Random Rizz\n"
            "/challenge - Daily Challenge\n\n"
            "Let's cook. 🔥"
        )
        return

    if text.startswith("/help"):
        await send_message(
            chat_id,
            "👑 RIZZ KING COMMANDS\n\n"
            "/start - Start the bot\n"
            "/help - Show this menu\n"
            "/nonchalant - Calm, unbothered replies\n"
            "/normal - Normal response style\n"
            "/random - Random Rizz\n"
            "/challenge - Daily Challenge\n\n"
            "You can also send text or voice notes."
        )
        return

    if text.startswith("/nonchalant"):
        user_modes[user_id] = "nonchalant"
        await send_message(
            chat_id,
            "😎 NONCHALANT MODE ACTIVATED.\n\n"
            "Calm. Confident. Unbothered.\n"
            "Rizz King has entered another level."
        )
        return

    if text.startswith("/normal"):
        user_modes[user_id] = "normal"
        await send_message(
            chat_id,
            "👑 NORMAL MODE ACTIVATED.\n\n"
            "Your Rizz King is back to normal."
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
Generate exactly THREE original, creative,
respectful conversation-opening lines.

Style: {style}

No Nigerian Pidgin.
Label Answer 1, Answer 2 and Answer 3.
Keep each line short and natural.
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
                "I couldn't process that voice note. "
                "Please try again."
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

