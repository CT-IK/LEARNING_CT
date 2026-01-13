# 🎤 В эфире подарок специально для кандидатов в ЦТ, рецепт бота

## А что это вообще?

Это телеграм-бот на aiogram, а точнее гайд по его написанию, который отвечает на команду `/swaga` рандомной строчкой из песен исполнителя ICEGERGERT. 


Также здесь есть хинты для написания доп.фичей.
Они направят вас в нужное русло, но их всё равно надо будет адаптировать под вашего бота. 

В моменте вам может показаться, что это какой-то дремучий лес, в котором невозможно разобраться, но на самом деле это далеко не так и если идти по этому пути, который описан в файле, очень много вещей станет понятнее и каждый момент по большому счету вытекает из предыдущего. Фреймворк Aiogram очень серьзный инструмент, и начинать изучение с него, значит быть ближе к пониманию работы больших сервисов, таких как neflix или wildberris, ведь они же тоже на чём-то написаны. 

Дорогу осилит идущий, а написание кода пишущий. Желаю успехов✈️.


---

## 📋 Что собственно говоря от вас требуется
В приготовлении любого блюда сначала надо собрать ингриденты 

- Создать правильную базовую файловую структуру
- Скачать гитхаб к себе на тачку, если ещё нет 
- Создать репозиторий на гитхабе
- Напистать .gitignore чтобы ненароком не залить секретные ключи
- Создать на амвере аккаунт или сделать запрос в личные сообщения ИК на получение места на сервере ЦТ, чтобы поднять всё докер композом
- СИЯТЬ !

---

## 🏗️ Структура проекта

```
swaga_bot/
│
├── main.py                 # Основной код бота (точка входа)
├── lyrics.py               # Словарь со строчками песен
├── .env                    # Токен бота (НЕ коммитить!)
├── .gitignore              # Игнорируемые файлы
├── requirements.txt        # Зависимости
└── README.md               # Инструкция по запуску
```

---

## 🚀 Установка и запуск

### Шаг 1: Получить токен бота

1. Найди [@BotFather](https://t.me/BotFather) в Telegram
2. Отправь команду `/newbot`
3. Придумай имя (например: `ICEGERGERT Swaga Bot`)
4. Придумай username (например: `icegergert_swaga_bot`) — **ВАЖНО:** должен заканчиваться на `bot`
5. Получи токен вида `123456789:ABCdefGHIjklMNOpqrsTUVwxyz`
6. Сохрани его — он понадобится дальше, он будет дальше в рецепте

### Шаг 2: Скачать python 

Надо скачать python версии 3.какая_по_кайфу, автор рекомендует 3.12

### Шаг 3: Создать виртуальное окружение

```bash
# Создать venv
python -m venv venv

# Активировать (macOS/Linux)
source venv/bin/activate

# Активировать (Windows)
.\venv\Scripts\activate
```

### Шаг 4: Установить зависимости

```bash
pip install aiogram

pip install python-dotenv
```

После этого сразу рекомендую сделать вот такой финт ушами, чтобы потом не 
забыть пропихнуть зависимости(библиотеки на которых работает наш бот) на хостинг

```bash
pip freeze > requirements.txt
```
Тут мы записали в файл requirements.txt версии наших библиотек
### Шаг 5: Создать .env файл

Создай файл `.env` в корне проекта и добавь токен:

```env
BOT_TOKEN=твой_токен_от_BotFather
```

### Шаг 6: Создаём входной файл нашего бота, а именно main.py

В этом файле мы будем творить, писать и фиксить ошибки нашего бота, 

## 📝 Код бота

### requirements.txt

Внутри этого файла, который мы кстати создали в прошлом пункте, уже лежит список библиотек


### .gitignore
Можно просто скопировать, он хороший(не кусается)

Этот файл нам нужен, чтобы гит не забрал с собой .env и другие лишние файлы, которые не должны оказаться в общем доступе
```gitignore
# Environment
.env
.env.local

# Virtual environment
venv/
env/

# Python
__pycache__/
*.pyc
*.pyo
*.pyd

# IDE
.vscode/
.idea/

# OS
.DS_Store
```

### lyrics.py

```python
"""
Словарь со строчками из песен ICEGERGERT
Добавь сюда свои любимые строчки из треков
"""

LYRICS = [
    # ВАЖНО: Здесь должны быть строчки из песен ICEGERGERT
    # Пример структуры (замени на реальные строчки):
    "Всё это кино не моё",
    "Дым, дым, казино и кхм",
    "П О Р Ш Е",
    "Танцую с лагавулином в руках",
    "Ну что ты братишка притих ?",
    "С В А Г А",
    # Добавь столько строчек, сколько хочешь
    # Минимум нужно 2 трека
]

# Можно также организовать по трекам:
LYRICS_BY_TRACKS = {
    "Название первого трека": [
        "Строчка 1",
        "Строчка 2",
        "Строчка 3",
    ],
    "Название второго трека": [
        "Строчка 1",
        "Строчка 2",
        "Строчка 3",
    ],
}
```

### main.py



```python
import asyncio
import random
import logging
from os import getenv
from aiogram import Bot, Dispatcher, F
from aiogram.types import Message
from aiogram.filters import Command
from dotenv import load_dotenv
from lyrics import LYRICS

# Загружаем переменные из .env
load_dotenv()

# Настройка логирования
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# Получаем токен из .env
BOT_TOKEN = getenv("BOT_TOKEN")

if not BOT_TOKEN:
    raise ValueError("BOT_TOKEN не найден в .env файле! Создай .env и добавь токен.")

# Создаем бота и диспетчер
bot = Bot(token=BOT_TOKEN)
dp = Dispatcher()


@dp.message(Command("start"))
async def cmd_start(message: Message):
    """Обработчик команды /start"""
    await message.answer(
        f"Йоу, {message.from_user.first_name}! 🎤\n\n"
        f"Я ICEGERGERT Swaga Bot!\n\n"
        f"Команды:\n"
        f"/swaga - получить рандомную строчку из песен\n"
        f"/help - помощь"
    )
# Когда ты думаешь, что написал чушь и это не заработает, то иди выпей чай. Помогает.

@dp.message(Command("help"))
async def cmd_help(message: Message):
    """Обработчик команды /help"""
    help_text = """
    🎵 Доступные команды:
    
    /start - начать работу с ботом
    /swaga - получить случайную строчку из песен ICEGERGERT
    /help - показать это сообщение
    
    Просто отправь /swaga и получи немного swag'a!
    """
    await message.answer(help_text)


@dp.message(Command("swaga"))
async def cmd_swaga(message: Message):
    """Обработчик команды /swaga - главная фича бота"""
    if not LYRICS:
        await message.answer("Упс, база строчек пуста! 😢")
        return
    
    # Выбираем случайную строчку
    random_line = random.choice(LYRICS)
    
    # Отправляем с эмодзи для стиля
    await message.answer(f"🎤 {random_line}")
    
 
# будет ловить все сообщения, которые не поймали первые хендлеры
@dp.message(F.text)
async def echo_with_hint(message: Message):
    """Обработчик всех остальных сообщений"""
    await message.answer(
        "Не понял тебя 🤔\n"
        "Попробуй команду /swaga для получения строчки из песни!"
    )


async def main():
    """Запуск бота"""
    logger.info("Bot started successfully!")
    logger.info("Listening for messages...")
    
    # Удаляем старые апдейты
    await bot.delete_webhook(drop_pending_updates=True)
    
    # Запускаем polling
    await dp.start_polling(bot)


if __name__ == "__main__":
    try:
        asyncio.run(main())
    except KeyboardInterrupt:
        logger.info("Bot stopped by user")
```

---

Немного поговорим про такую вещь как хендлеры и диспетчер. 

Основаная идея в том, что когда пользователь пишет в чат, то наш бот пытается уловить знакомые команды,
которые прописаны у него в нашем коде. 
В примере ниже это команда /start, она может называться как угодно, но записав её, бот будет как-то отвечать.

@dp.message(Command("start")) - это декоратор, который сделан из нашего диспетчера, в данном случае все сообщения бота ловит диспетчер, а дальше каждую функцию мы в него оборачиваем

```python
dp = Dispatcher()


@dp.message(Command("start"))
async def cmd_start(message: Message):
    """Обработчик команды /start"""
    await message.answer('привет')
```


## 🎯 Как заполнить lyrics.py

1. Найди тексты песен ICEGERGERT (минимум 2 трека)
2. Выбери самые интересные/запоминающиеся строчки, но чуть-чуть помни про цензуру
3. Добавь их в список `LYRICS` в `lyrics.py`

**Пример:**

```python
LYRICS = [
    "Твоя любимая строчка 1",
    "Твоя любимая строчка 2",
    "Твоя любимая строчка 3",
    # ... и так далее
]
```

💡 **Совет:** Чем больше строчек, тем разнообразнее ответы бота!

---

## 🎓 Доп.хинты — Как улучшить своего бота

Базовый бот готов, но его можно сделать намного хайпове! Ниже — идеи для улучшения если понравилось возиться и что-то писать . **Твоя задача** — понять логику и адаптировать под swaga-бота. Это не обязтально для задания

### 💡 Хинт 1: Счетчик популярности

**Идея:** Считай, сколько раз пользователи вызвали команду.

**Пример на другой теме (кофейня):**
```python
# Переменная для подсчета
coffee_sold = 0

@dp.message(Command("buy_coffee"))
async def buy_coffee(message: Message):
    global coffee_sold
    coffee_sold += 1
    await message.answer(f"☕ Кофе готов! Продано сегодня: {coffee_sold}")

@dp.message(Command("stats"))
async def show_stats(message: Message):
    await message.answer(f"📊 Продано кофе: {coffee_sold}")
```

**Твоя задача:**
- Как адаптировать это для подсчета использований `/swaga`?
- Где разместить счетчик?
- Как показать статистику пользователю?

---

### 💡 Хинт 2: Несколько источников данных

**Идея:** Добавь еще одну команду, которая берет данные из другого списка.

**Пример на другой теме (зоопарк):**
```python
animals = ["🦁 Лев", "🐘 Слон", "🦒 Жираф"]
facts = ["Львы спят 20 часов в день", "Слоны не умеют прыгать"]

@dp.message(Command("animal"))
async def random_animal(message: Message):
    animal = random.choice(animals)
    await message.answer(animal)

@dp.message(Command("fact"))
async def random_fact(message: Message):
    fact = random.choice(facts)
    await message.answer(f"💡 {fact}")
```

**Твоя задача:**
- Что еще можно добавить кроме строчек? (названия треков? факты об артисте?)
- Создай новый список данных в `lyrics.py`
- Добавь команду для работы с ним

---

### 💡 Хинт 3: Персонализация

**Идея:** Используй информацию о пользователе для персонализированных ответов.

**Пример на другой теме (игра):**
```python
import datetime

@dp.message(Command("hello"))
async def greet(message: Message):
    hour = datetime.datetime.now().hour
    name = message.from_user.first_name
    
    if hour < 12:
        greeting = "Доброе утро"
    elif hour < 18:
        greeting = "Добрый день"
    else:
        greeting = "Добрый вечер"
    
    await message.answer(f"{greeting}, {name}!")
```

**Твоя задача:**
- Как сделать приветствие в `/start` более персональным?
- Можно ли использовать имя пользователя в ответах?
- Какую еще информацию можно использовать? (подсказка: `message.from_user`)

---

### 💡 Хинт 4: Улучшенное форматирование

**Идея:** Сделай ответы бота визуально привлекательными.

**Пример на другой теме (погода):**
```python
@dp.message(Command("weather"))
async def weather(message: Message):
    response = """
🌤 Прогноз погоды

Температура: +15°C
Влажность: 60%
Ветер: 5 м/с

━━━━━━━━━━━━━━━
Хорошего дня! ☀️
    """
    await message.answer(response)
```

**Твоя задача:**
- Как красиво оформить вывод строчки из песни?
- Какие эмодзи подходят для музыкального бота?
- Можно ли добавить разделители или рамки?

---

### 💡 Хинт 5: Категории / Альбомы

**Идея:** Организуй данные по категориям и дай выбор пользователю.

**Пример на другой теме (библиотека):**
```python
books = {
    "fantasy": ["Властелин колец", "Гарри Поттер", "Хоббит"],
    "detective": ["Шерлок Холмс", "Пуаро", "Коломбо"],
}

@dp.message(Command("fantasy"))
async def get_fantasy(message: Message):
    book = random.choice(books["fantasy"])
    await message.answer(f"📖 Рекомендую: {book}")

@dp.message(Command("detective"))
async def get_detective(message: Message):
    book = random.choice(books["detective"])
    await message.answer(f"🔍 Рекомендую: {book}")
```

**Твоя задача:**
- Как организовать строчки по трекам или альбомам?
- Создай словарь в `lyrics.py` с категориями
- Добавь команды для каждой категории (например `/track1`, `/track2`)

---

### 💡 Хинт 6: Проверка на пустые данные

**Идея:** Убедись, что бот не упадет при пустых данных.

**Пример на другой теме (магазин):**
```python
cart = []

@dp.message(Command("checkout"))
async def checkout(message: Message):
    if not cart:
        await message.answer("🛒 Корзина пуста! Добавь товары.")
        return
    
    items = "\n".join(cart)
    await message.answer(f"📦 Ваш заказ:\n{items}")

@dp.message(Command("add"))
async def add_item(message: Message):
    cart.append("Товар")
    await message.answer("✅ Добавлено в корзину!")
```

**Твоя задача:**
- Что будет, если `LYRICS` пуст?
- Добавь проверку в команду `/swaga`
- Какое сообщение показать пользователю?

---

### 💡 Хинт 7: Inline-кнопки (продвинуто)

**Идея:** Добавь кнопки под сообщениями для удобства.

**Пример на другой теме (викторина):**
```python
from aiogram.types import InlineKeyboardMarkup, InlineKeyboardButton, CallbackQuery

@dp.message(Command("quiz"))
async def quiz(message: Message):
    keyboard = InlineKeyboardMarkup(inline_keyboard=[
        [InlineKeyboardButton(text="Ответ А", callback_data="answer_a")],
        [InlineKeyboardButton(text="Ответ Б", callback_data="answer_b")]
    ])
    await message.answer("Сколько будет 2+2?", reply_markup=keyboard)

@dp.callback_query(F.data == "answer_a")
async def process_answer(callback: CallbackQuery):
    await callback.message.edit_text("✅ Правильно!")
    await callback.answer()
```

**Твоя задача:**
- Можно ли добавить кнопки выбора категории/трека?
- Изучи `InlineKeyboardMarkup` и `InlineKeyboardButton`
- Как обработать нажатие кнопки через `callback_query`?

---

### 💡 Хинт 8: Информация "О боте"

**Идея:** Добавь команду с информацией об артисте или боте.

**Пример на другой теме (игровой бот):**
```python
@dp.message(Command("about"))
async def about(message: Message):
    info = """
🎮 О боте

Версия: 1.0
Создатель: @username
Функций: 5

Этот бот создан для развлечения!
    """
    await message.answer(info)
```

**Твоя задача:**
- Добавь команду `/about` с информацией об ICEGERGERT
- Можно добавить ссылки на соцсети артиста
- Расскажи, сколько строчек в базе

---

## 🎯 Как работать с хинтами?

1. **Читай пример** на отвлеченной теме
2. **Пойми логику** — как это работает?
3. **Подумай** — как применить к swaga-боту?
4. **Пиши код сам** — не копируй, а адаптируй!
5. **Тестируй** — проверяй работу команд

**Важно:** Примеры даны специально на других темах, чтобы ты **думал**, а не копировал код!

---

## 🌐 Деплой на сервер (опционально)

### Вариант 1: Amvera Cloud (самый простой)

1. Зарегистрируйся на [amvera.ru](https://amvera.ru)
2. Создай новый проект
3. Подключи свой GitHub репозиторий, или же просто воспользуйся панелью управления и перекинь файлы руками
4. Добавь переменную окружения `BOT_TOKEN` в настройках проекта
5. Amvera автоматически запустит бота

**Важно для Amvera:**
- Есть два типа загрузки, вручную перекидывать код и использовать гитхаб, если опыта не достаточно, то рекомендую вручную переносить просто через консоль амверы

### Вариант 2: Docker (более продвинуто, но рекомендуется и проще, учитвая что все нужные файлы написаны)

Нужно просто создать файлы с такими названиями и поместить в них эти участки кода. 

Глобально задача стоит так, вы запускаете бота у себя через:

```bash
python main.py # смотрите чтобы вы были в директории 
```

**Dockerfile:**

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["python", "main.py"]
```

**docker-compose.yml:**

```yaml
version: '3.8'

services:
  bot:
    build: .
    env_file:
      - .env
    restart: unless-stopped
```

**Запуск:**

```bash
docker-compose up -d
```

### Вариант 3: VPS (Linux сервер)

```bash
# На сервере
git clone https://github.com/твой-username/swaga_bot.git
cd swaga_bot
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Создать .env с токеном
nano .env

# Запустить в фоне
nohup python main.py &
```

---

## 📤 Как выложить на GitHub

### Первый раз

```bash
# Инициализировать репозиторий
git init

# Добавить все файлы (кроме .env — он в .gitignore)
git add .

# Создать первый коммит
git commit -m "feature: начальная версия swaga бота"

# Создать репозиторий на GitHub (через веб-интерфейс)
# Потом подключить его:
git remote add origin https://github.com/твой-username/swaga_bot.git

# Отправить код
git branch -M main
git push -u origin main
```

### Дальнейшие обновления

```bash
# Посмотреть что изменилось
git status

# Добавить изменения
git add .

# Создать коммит
git commit -m "feature: добавил больше строчек"

# Отправить на GitHub
git push origin main
```

---

## ✅ Чеклист перед сдачей

- [ ] Бот отвечает на `/swaga` случайной строчкой
- [ ] В коде есть строчки минимум из 2 треков
- [ ] `.env` файл в `.gitignore` (токен НЕ на GitHub!)
- [ ] Код выложен на GitHub в открытом репозитории
- [ ] `README.md` с инструкцией по запуску
- [ ] Бот запускается локально без ошибок
- [ ] (Опционально) Бот задеплоен на сервер
- [ ] (Опционально) Есть дополнительные команды

---

## 🐛 Частые проблемы

### Бот не запускается

```bash
# Проверь, что токен в .env правильный
cat .env

# Проверь, что установлены все зависимости
pip install -r requirements.txt

# Проверь логи
python main.py
```

### Бот не отвечает на команды

- Убедись, что бот запущен (`python main.py` должен работать)
- Проверь, что токен правильный
- Напиши `/start` в боте

### Git не добавляет .env (это правильно!)

`.env` должен быть в `.gitignore`, это защищает твой токен.

### Ошибка "BOT_TOKEN не найден"

Создай `.env` файл в корне проекта с токеном:
```
BOT_TOKEN=твой_токен_здесь
```

---

## 💡 Идеи для улучшения (опционально)

1. **Статистика команд** — сколько раз вызвали `/swaga`
2. **Inline кнопки** — выбор трека через кнопки
3. **База данных** — сохранение любимых строчек пользователей
4. **Поиск по словам** — найти строчку с определенным словом
5. **Админ-команды** — добавление новых строчек через бота

---

## 📚 Полезные ссылки

- [Документация aiogram 3.x](https://docs.aiogram.dev/)
- [Как получить токен бота](https://core.telegram.org/bots#botfather)
- [GitHub — создание репозитория](https://docs.github.com/en/get-started/quickstart/create-a-repo)
- [Amvera Cloud документация](https://amvera.ru/docs)

---

## ❓ Вопросы?

Если что-то не получается — это нормально! Задавай вопросы в личные сообщения группы Информационного комитета.

**P.S.** Даже если не всё получится сделать — не страшно. Главное попытаться и показать что получилось! 💪

---

Джеб, ушёл джеб, ушёл джет✈️!
