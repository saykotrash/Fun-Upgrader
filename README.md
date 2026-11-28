# Fun-Upgrader
⚡ Black &amp; white upgrader prank mini-game: custom photos, suspense spin, sounds, RU/EN. Single HTML file. | Чёрно-белый апгрейдер-приколюха в одном файле
# ⚡ Upgrader / Апгрейдер

**EN:** A black-and-white "upgrader" mini-game in a single HTML file. Upload your photo, upload the item you want, hit **SPIN** and watch the pointer crawl toward the green zone. Built for pranks and fun with friends.

**RU:** Чёрно-белая мини-игра «апгрейдер» в одном HTML-файле. Вставь свою фотку и фотку того, что хочешь получить, нажми **КРУТИТЬ** и смотри, как стрелка медленно ползёт к зелёной зоне. Сделано для приколов с друзьями.

> ⚠️ **Entertainment only / Только для развлечения.** No real money, no betting, no accounts. By default the result is predetermined (a prank mode) and it can be switched off in the settings. / Никаких реальных денег и ставок. По умолчанию результат заранее задан (режим-приколов), его можно выключить в настройках.

---

## Features / Возможности

- 🖼 Two photo cards (yours and the target), uploaded right in the browser / две карточки с фотками, загружаются прямо в браузере
- 🏷 Custom name and price under each card / своё имя и цена под каждой карточкой
- 🎡 Wheel with a chance from 1% to 95% (quick presets 1 / 5 / 10 / 25 / 50) / колесо с шансом от 1% до 95% и быстрые кнопки
- 😮 Suspense animation: fast spin → slow creep → pause with heartbeat → final push / интрига: быстрый разгон → медленное подползание → пауза с сердцебиением → финальный толчок
- 🔊 Sounds: ticking, heartbeat, win and lose melodies (Web Audio, no files) / звуки без внешних файлов
- 🎉 Confetti and vibration on win / конфетти и вибрация при выигрыше
- 🎚 **Always win** switch: ON = guaranteed win, OFF = fair random with near-miss on loss / переключатель «Всегда выпадает»: ВКЛ = гарантированный выигрыш, ВЫКЛ = честный рандом
- ↺ Reset animation button / кнопка сброса анимации
- 🌐 **RU / EN** language switcher (remembered between visits) / переключатель языка RU / EN с запоминанием
- 📱 Mobile-first, works offline, zero dependencies / для телефона, работает офлайн, без зависимостей

## Usage / Как пользоваться

1. Open `index.html` in any modern browser / Открой `index.html` в браузере.
2. Tap both cards to add photos / Нажми на обе карточки и добавь фотки.
3. Pick a chance, set names and prices at the bottom / Выбери шанс, внизу задай имена и цены.
4. Press **SPIN / КРУТИТЬ** / Нажми кнопку.

## Deploy on GitHub Pages / Публикация на GitHub Pages

1. Put `index.html` in the repo root / Положи `index.html` в корень репозитория.
2. **Settings → Pages → Deploy from a branch → `main` / root**.
3. Your site will be at `https://<username>.github.io/<repo>/`.

## Tech / Технологии

Vanilla HTML + CSS + JavaScript, one file. Web Audio API for sounds, Canvas for confetti, SVG for the wheel. No build step.

## Customize / Настройка

- Spin timing: constants `T1, T2, P, T3` in the `$('go').onclick` handler / тайминги прокрутки.
- Add a language: extend the `I` object with a new key and add a button to `.lang` / добавить язык.

## License / Лицензия

MIT
