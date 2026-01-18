# 🚀 Инструкция по запуску в Telegram

## Шаг 1: Создание бота

1. Откройте Telegram и найдите **@BotFather**
2. Отправьте `/newbot`
3. Введите имя бота: `Life Tracker`
4. Введите username: `my_life_tracker_123_bot` (должен заканчиваться на `_bot`)
5. Скопируйте и сохраните **токен бота**

## Шаг 2: Размещение на GitHub Pages (бесплатно)

### 2.1 Создайте репозиторий на GitHub

1. Зайдите на https://github.com
2. Нажмите "New repository"
3. Назовите: `life-tracker` (или любое другое название)
4. Сделайте **Public**
5. Нажмите "Create repository"

### 2.2 Загрузите файлы

**Вариант A: Через веб-интерфейс GitHub**
1. Нажмите "uploading an existing file"
2. Перетащите все файлы из папки `demo mini-app`
3. Нажмите "Commit changes"

**Вариант B: Через Git (если установлен)**
```bash
cd "c:\Users\d8083\Downloads\demo mini-app"
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/ВАШЕ_ИМЯ/life-tracker.git
git push -u origin main
```

### 2.3 Включите GitHub Pages

1. Зайдите в Settings репозитория
2. Найдите раздел "Pages" (в левом меню)
3. В Source выберите: `Deploy from a branch`
4. В Branch выберите: `main` и папку `/ (root)`
5. Нажмите "Save"
6. Подождите 1-2 минуты
7. Ваш URL будет: `https://ВАШЕ_ИМЯ.github.io/life-tracker/`

## Шаг 3: Подключение к боту

1. Вернитесь в Telegram к **@BotFather**
2. Отправьте `/mybots`
3. Выберите вашего бота
4. Нажмите "Bot Settings"
5. Нажмите "Menu Button"
6. Нажмите "Configure menu button"
7. Отправьте URL: `https://ВАШЕ_ИМЯ.github.io/life-tracker/`
8. Отправьте название кнопки: `Открыть`

### Альтернатива: Web App кнопка

1. Отправьте `/mybots` в @BotFather
2. Выберите бота → "Bot Settings" → "Configure Web App"
3. Введите URL вашего приложения

## Шаг 4: Тестирование

1. Откройте вашего бота в Telegram
2. Нажмите кнопку в меню (hamburger menu слева от поля ввода)
3. Приложение откроется внутри Telegram! 🎉

---

## Альтернативные хостинги

### Vercel (рекомендую)
1. Зайдите на https://vercel.com
2. Войдите через GitHub
3. Нажмите "New Project"
4. Импортируйте репозиторий life-tracker
5. Нажмите "Deploy"
6. Получите URL вида `life-tracker.vercel.app`

### Netlify
1. Зайдите на https://netlify.com
2. Drag & drop папку с проектом
3. Получите URL вида `life-tracker.netlify.app`

---

## Быстрый тест без хостинга (ngrok)

Если хотите протестировать локально:

1. Установите ngrok: https://ngrok.com/download
2. Запустите локальный сервер:
   ```
   npx -y serve "c:\Users\d8083\Downloads\demo mini-app" -p 3000
   ```
3. В другом терминале:
   ```
   ngrok http 3000
   ```
4. Скопируйте HTTPS URL от ngrok
5. Используйте этот URL в BotFather

⚠️ Внимание: ngrok URL меняется при каждом запуске (в бесплатной версии)

---

## Полезные команды BotFather

- `/setname` — изменить имя бота
- `/setdescription` — описание при открытии бота
- `/setabouttext` — короткое описание в профиле
- `/setuserpic` — установить аватар бота
- `/setcommands` — добавить команды бота
