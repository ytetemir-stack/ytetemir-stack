# Hi, I'm Temirlan Yermukhan 👋

🎓 Student at **Innotech powered by Arizona State University** in Almaty, Kazakhstan
🤖 I build Telegram bots, automation pipelines and games
🌱 Currently learning operating system internals and Roblox game development

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black)
![Telegram Bots](https://img.shields.io/badge/Telegram_Bots-26A5E4?logo=telegram&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Claude API](https://img.shields.io/badge/Claude_API-D97757?logo=anthropic&logoColor=white)
![Roblox Studio](https://img.shields.io/badge/Roblox_Studio-000000?logo=roblox&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)

## 🚀 Projects

| Project | What it is | Stack |
|---|---|---|
| 🎓 [**Canvas Buddy**](https://github.com/ytetemir-stack/canvas-buddy-bot) | Telegram study assistant for Canvas LMS: deadlines, grades and alerts, GPA, exam timetable, homework submission from Telegram and an AI tutor. Live at [@canvas_buddy_kz_bot](https://t.me/canvas_buddy_kz_bot) | Python, Canvas API, Claude, Docker |
| 🛃 [**Customs Declarant Bot**](https://github.com/ytetemir-stack/customs-declarant-bot-showcase) | AI assistant for customs brokers in Kazakhstan: translates Chinese shipping documents into Russian PDFs, picks and verifies EAEU HS codes, drafts declaration box 31, cross-checks document packages and calculates duties at the National Bank rate. Runs in production with prepaid billing in KZT. Live at [@declarantkz_bot](https://t.me/declarantkz_bot) | Python, Claude API (tool use), SQLite, WeasyPrint, Docker |
| ✨ [**CURIO**](https://github.com/ytetemir-stack/curio-bot) *(team project, invite-only pilot)* | AI companion in Telegram that offers a short activity instead of scrolling: quizzes, games, stories and daily challenges matched to mood and free time, in English, Russian and Kazakh. Pseudonymous by design: message texts are not stored, reminder IDs are encrypted. Bot: [@curio_innotech_bot](https://t.me/curio_innotech_bot) | Python, aiogram, Claude API, SQLite, Docker |
| 💱 [**nbrk**](https://github.com/ytetemir-stack/nbrk) | Python library for the official exchange rates of the National Bank of Kazakhstan: rates for any date, conversion in `Decimal`, sync and async API, CLI, zero dependencies | Python, PyPI, GitHub Actions |
| 📄 [**qujat**](https://github.com/ytetemir-stack/qujat) | Python library for Kazakhstan paperwork: checks IIN, BIN and IBAN and explains the mistake in Russian, Kazakh or English, spells tenge amounts and dates in words, spots IDs damaged by Excel and masks IDs in logs. Follows the official rules, zero dependencies | Python, pytest, mypy, GitHub Actions |
| 🧪 [**strictgram**](https://github.com/ytetemir-stack/strictgram) | Local Telegram Bot API for end-to-end bot tests that refuses bad requests with the real server's error texts, so mistakes surface before production. Formatting rules are ported from TDLib and checked on its own test cases. Works with python-telegram-bot, aiogram and pyTelegramBotAPI, zero dependencies | Python, pytest, GitHub Actions |
| 🛡️ [**qarauyl**](https://github.com/ytetemir-stack/qarauyl) | Telegram watchman for a server with Dockerised bots. Besides crashes, disk and memory it catches what "Up 3 days" hides: a bot that runs but no longer reads messages, a SQLite backup that opens but is empty, an error never seen before. Tested by breaking real containers in CI, zero dependencies | Python, Docker Engine API, SQLite, GitHub Actions |
| 🐚 [**cshell**](https://github.com/ytetemir-stack/c-shell) | Unix shell written from scratch in C on raw system calls: pipes, redirections, background jobs, job control (Ctrl+Z, `fg`, `bg`) and signal handling, with process groups and terminal control. Tested through a real pty and AddressSanitizer in CI | C11, POSIX (fork/exec/wait), Make, GitHub Actions |
| 📼 [**proctape**](https://github.com/ytetemir-stack/proctape) | Records every process a command creates and draws an interactive HTML timeline: who started what, how long it ran, how it ended, and the critical path that decided the total time. Built on `ptrace`, zero dependencies, tested on x86 and ARM with sanitizers in CI | C11, ptrace, JavaScript, GitHub Actions |
| 🎬 [**Multiki Autopilot**](https://github.com/ytetemir-stack/multiki-autopilot) | AI pipeline that makes one original vertical cartoon a day, from trend analysis and script to voice, animation and YouTube upload | Python, TTS, YouTube Data API |
| 🎮 [**Roblox Warzone**](https://github.com/ytetemir-stack/roblox-warzone) *(in progress)* | Warzone-style battle royale in Roblox | Luau, Roblox Studio, Rojo |
