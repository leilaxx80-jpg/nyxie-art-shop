from aiogram import Router
from aiogram.types import Message

router = Router()

MAINTENANCE_MODE = True

@router.message()
async def maintenance_message(message: Message):
    if MAINTENANCE_MODE:
        await message.answer(
            "♡ nyxie art shop ♡\n\n"
            "🛠 Технические работы\n\n"
            "Наш бот временно недоступен. "
            "Мы исправляем неполадки и обновляем магазин.\n\n"
            "Спасибо за ожидание! ♡"
        )
