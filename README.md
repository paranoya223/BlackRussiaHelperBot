# BlackRussiaHelperBot
BLACK RUSSIA Telegram Bot
import os
import sqlite3
import socket
import struct
import asyncio
import json
from datetime import time, datetime, timedelta
from zoneinfo import ZoneInfo

from telegram import Update, ReplyKeyboardMarkup
from telegram.ext import (
    Application, CommandHandler, ContextTypes
)

TOKEN = os.environ["BOT_TOKEN"]
DB = "bot.db"

def db():
    return sqlite3.connect(DB)

def init_db():
    with db() as c:
        c.execute("""CREATE TABLE IF NOT EXISTS users (
            chat INTEGER PRIMARY KEY,
            tz TEXT DEFAULT 'Europe/Moscow',
            drops TEXT DEFAULT '[]'
        )""")
        c.execute("""CREATE TABLE IF NOT EXISTS servers (
            chat INTEGER, name TEXT, ip TEXT, port INTEGER,
            PRIMARY KEY(chat, name)
        )""")

def get_user(chat):
    with db() as c:
        c.execute("INSERT OR IGNORE INTO users(chat) VALUES(?)", (chat,))
        return c.execute(
            "SELECT tz, drops FROM users WHERE chat=?", (chat,)
        ).fetchone()

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    get_user(update.effective_chat.id)
    keyboard = [
        ["📊 Онлайн серверов", "🔔 Настроить дроп"],
        ["🖥 Мои серверы", "❓ Помощь"]
    ]
    await update.message.reply_text(
        "🖤 BLACK RUSSIA MONITOR\n\nВыбери действие:",
        reply_markup=ReplyKeyboardMarkup(keyboard, resize_keyboard=True)
    )

async def help_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "/online — посмотреть онлайн\n"
        "/addserver RED 80.66.82.46 5125 — добавить сервер\n"
        "/delserver RED — удалить сервер\n"
        "/servers — мои серверы\n"
        "/drop 12:00 16:00 20:00 — время дропа\n"
        "/timezone Europe/Moscow — часовой пояс\n"
    )

async def notify(context):
    data = context.job.data
    await context.bot.send_message(
        data["chat"],
        data["message"]
    )

def schedule_drops(app, chat, tz, drops):
    for job in app.job_queue.get_jobs_by_name(f"drop_{chat}"):
        job.schedule_removal()

    zone = ZoneInfo(tz)

    for value in drops:
        h, m = map(int, value.split(":"))
        target = datetime(2000, 1, 1, h, m)
        for minutes in (10, 5, 1, 0):
            moment = target - timedelta(minutes=minutes)
            app.job_queue.run_daily(
                notify,
                time=time(moment.hour, moment.minute, tzinfo=zone),
                name=f"drop_{chat}",
                data={
                    "chat": chat,
                    "message": (
                        f"🎁 ДРОП BLACK RUSSIA!\n"
                        f"До начала: {minutes} мин."
                        if minutes else "🚀 ДРОП НАЧАЛСЯ!"
                    )
                }
            )

async def drop(update: Update, context: ContextTypes.DEFAULT_TYPE):
    chat = update.effective_chat.id
    if not context.args:
        await update.message.reply_text(
            "Напиши время, например:\n/drop 12:00 16:00 20:00"
        )
        return

    try:
        for x in context.args:
            h, m = map(int, x.split(":"))
            if not (0 <= h < 24 and 0 <= m < 60):
                raise ValueError()
    except ValueError:
        await update.message.reply_text("Неверное время. Пример: 12:00")
        return

    tz, _ = get_user(chat)
    drops = context.args

    with db() as c:
        c.execute("UPDATE users SET drops=? WHERE chat=?",
                  (json.dumps(drops), chat))

    schedule_drops(context.application, chat, tz, drops)
    await update.message.reply_text(
        "✅ Расписание сохранено!\n" + "\n".join(drops)
    )

async def timezone_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not context.args:
        await update.message.reply_text(
            "Пример: /timezone Europe/Moscow"
        )
        return
    tz = context.args[0]
    try:
        ZoneInfo(tz)
    except Exception:
        await update.message.reply_text("Неизвестный часовой пояс.")
        return

    chat = update.effective_chat.id
    _, drops = get_user(chat)
    with db() as c:
        c.execute("UPDATE users SET tz=? WHERE chat=?", (tz, chat))
    schedule_drops(context.application, chat, tz, json.loads(drops))
    await update.message.reply_text("✅ Часовой пояс изменён: " + tz)

def samp_query(ip, port):
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
        sock.settimeout(3)
        packet = (
            b"SAMP"
            + bytes(map(int, ip.split(".")))
            + struct.pack("<H", port)
            + b"i"
        )
        sock.sendto(packet, (ip, port))
        data, _ = sock.recvfrom(4096)
        sock.close()

        if len(data) < 11 or data[0:1] != b"i":
            return None

        players = struct.unpack_from("<H", data, 2)[0]
        maximum = struct.unpack_from("<H", data, 4)[0]
        return players, maximum
    except Exception:
        return None

async def online(update: Update, context: ContextTypes.DEFAULT_TYPE):
    chat = update.effective_chat.id
    with db() as c:
        servers = c.execute(
            "SELECT name, ip, port FROM servers WHERE chat=?",
            (chat,)
        ).fetchall()

    if not servers:
        await update.message.reply_text(
            "Серверов пока нет.\nДобавь сервер командой:\n"
            "/addserver RED 80.66.82.46 5125"
        )
        return

    await update.message.reply_text("🔎 Проверяю серверы...")
    result = ["📊 ОНЛАЙН BLACK RUSSIA\n"]

    for name, ip, port in servers:
        data = await asyncio.to_thread(samp_query, ip, port)
        if data:
            result.append(f"🟢 {name}: {data[0]}/{data[1]}")
        else:
            result.append(f"⚪ {name}: нет ответа")

    await update.message.reply_text("\n".join(result))

async def addserver(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if len(context.args) != 3:
        await update.message.reply_text(
            "Пример:\n/addserver RED 80.66.82.46 5125"
        )
        return

    name, ip, port = context.args
    try:
        socket.inet_aton(ip)
        port = int(port)
        if not 1 <= port <= 65535:
            raise ValueError()
    except ValueError:
        await update.message.reply_text("Неверный IP или порт.")
        return

    with db() as c:
        c.execute(
            "INSERT OR REPLACE INTO servers VALUES(?,?,?,?)",
            (update.effective_chat.id, name.upper(), ip, port)
        )
    await update.message.reply_text("✅ Сервер добавлен: " + name.upper())

async def delserver(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not context.args:
        await update.message.reply_text("Пример: /delserver RED")
        return
    with db() as c:
        c.execute(
            "DELETE FROM servers WHERE chat=? AND name=?",
            (update.effective_chat.id, context.args[0].upper())
        )
    await update.message.reply_text("🗑 Сервер удалён.")

async def servers(update: Update, context: ContextTypes.DEFAULT_TYPE):
    with db() as c:
        rows = c.execute(
            "SELECT name, ip, port FROM servers WHERE chat=?",
            (update.effective_chat.id,)
        ).fetchall()
    if not rows:
        await update.message.reply_text("Список серверов пуст.")
        return
    await update.message.reply_text(
        "\n".join(f"{n} — {ip}:{p}" for n, ip, p in rows)
    )

async def post_init(app):
    init_db()
    with db() as c:
        users = c.execute("SELECT chat, tz, drops FROM users").fetchall()
    for chat, tz, drops in users:
        try:
            schedule_drops(app, chat, tz, json.loads(drops))
        except Exception:
            pass

async def button_text(update: Update, context: ContextTypes.DEFAULT_TYPE):
    text = update.message.text
    if text == "📊 Онлайн серверов":
        await online(update, context)
    elif text == "🔔 Настроить дроп":
        await update.message.reply_text(
            "Напиши /drop и время.\nПример: /drop 12:00 16:00 20:00"
        )
    elif text == "🖥 Мои серверы":
        await servers(update, context)
    elif text == "❓ Помощь":
        await help_cmd(update, context)

def main():
    init_db()
    app = Application.builder().token(TOKEN).post_init(post_init).build()

    app.add_handler(CommandHandler("start", start))
    app.add_handler(CommandHandler("help", help_cmd))
    app.add_handler(CommandHandler("drop", drop))
    app.add_handler(CommandHandler("timezone", timezone_cmd))
    app.add_handler(CommandHandler("online", online))
    app.add_handler(CommandHandler("addserver", addserver))
    app.add_handler(CommandHandler("delserver", delserver))
    app.add_handler(CommandHandler("servers", servers))
    app.add_handler(
        __import__("telegram.ext", fromlist=["MessageHandler"]).MessageHandler(
            __import__("telegram.ext", fromlist=["filters"]).filters.TEXT
            & ~__import__("telegram.ext", fromlist=["filters"]).filters.COMMAND,
            button_text
        )
    )

    app.run_polling()

if __name__ == "__main__":
    main()
