# KAI-CORE
Hybrid system-level voice AI assistant for Android (MacroDroid + Groq/OpenRouter + SherpaTTS)
KAI Core — Hybrid System-Level AI Assistant for Android (v1.0)

English | Русский
KAI Core is a lightweight, low-latency, system-integrated voice AI assistant for Android built around an event-driven automation pipeline (MacroDroid), multi-tier LLM inference (Groq + OpenRouter fallback), and offline neural text-to-speech (SherpaTTS).

Architecture & Inference Pipeline

Показать код

Key Features

• Zero-Latency Local Interruption: Saying "Стоп" terminates the session locally without consuming API tokens.
• Resilient Multi-Model Routing: Round-robin model rotation on Groq (~300 req/day) paired with an automatic OpenRouter fallback gateway for uninterrupted availability across regions.
• Tag-Based Function Calling: Regex routing executes OS intents directly: [TORCH_ON/OFF], [SILENT/SOUND_ON], [ALARM:HH:MM], [CALL:+7XXXXXXXXXX], [OPEN:package.name], [MEDIA_NEXT/PREV/PAUSE/PLAY], [SEARCH:query].
• Offline Neural Voice (SherpaTTS): On-device neural speech synthesis with Cyrillic transliteration rules for accurate pronunciation.

Quick Setup

1. Install MacroDroid and SherpaTTS (set as the default Android TTS engine).
2. Import KAI_Core_v1.0.macro into MacroDroid.
3. Replace placeholder headers in the HTTP POST actions with your API keys (Bearer YOUR_GROQ_API_KEY and Bearer YOUR_OPENROUTER_API_KEY).
4. Grant required Android permissions (Microphone, Modify System Settings, Phone, Overlay).

KAI Core — Гибридный системный ИИ-ассистент для Android (v1.0)

KAI Core — системный голосовой ИИ-ассистент для Android, объединяющий событийную оркестрацию ОС (MacroDroid), отказоустойчивый каскад языковых моделей (Groq + резервный шлюз OpenRouter) и офлайн-синтез речи на нейросети (SherpaTTS).

Ключевые возможности

• Мгновенный локальный выход: Команда «Стоп» завершает сессию локально на устройстве без обращения к API и траты лимитов.
• Отказоустойчивая маршрутизация LLM:
	• Основной контур (Groq): автоматическая круговая ротация моделей при достижении дневного лимита HTTP 429 (gpt-oss-120b → qwen3.8-27b → gpt-oss-20b, суммарно ~300 запросов в сутки).
	• Резервный контур (OpenRouter): автоматическое переключение при недоступности основного шлюза в регионе без необходимости ручного вмешательства.
• Выполнение системных команд (Function Calling): Извлечение спец-тегов через регулярные выражения для управления смартфоном поверх любых окон:
	• [TORCH_ON] / [TORCH_OFF] — управление вспышкой/фонариком.
	• [SILENT] / [SOUND_ON] — переключение звукового профиля.
	• [ALARM:ЧЧ:ММ] — установка системного будильника.
	• [CALL:номер] — голосовой вызов контактов по имени или роли.
	• [OPEN:имя_пакета] — быстрый запуск приложений по системным именам пакетов Android.
	• [MEDIA_NEXT] / [MEDIA_PREV] / [MEDIA_PAUSE] / [MEDIA_PLAY] — управление медиасессией поверх активных окон.
	• [SEARCH:запрос] — голосовой поиск в браузере.
• Офлайн-озвучка (SherpaTTS): Локальный синтез речи без задержек сети с правилами транслитерации чисел и названий приложений в кириллицу.
• Контекстная память: Передача в системный промпт актуального времени, даты, заряда батареи и очищенной истории диалога (chat_history).

Установка и запуск

1. Установите MacroDroid и SherpaTTS (выберите SherpaTTS как основной движок синтеза речи в настройках Android).
2. Импортируйте файл KAI_Core_v1.0.macro в MacroDroid.
3. В действиях HTTP-запрос (POST) подставьте свои API-ключи в заголовок Authorization (Bearer YOUR_GROQ_API_KEY и Bearer YOUR_OPENROUTER_API_KEY).
4. При необходимости обновите список контактов и пакетов приложений в системном промпте.
5. Выдайте MacroDroid необходимые системные разрешения (микрофон, телефон, изменение системных настроек, показ поверх других окон).

Дорожная карта (Roadmap)

• v1.0 (Текущий релиз): Голосовой пайплайн, ротация моделей Groq, резервный шлюз OpenRouter, системные команды через Regex, локальный синтез SherpaTTS.
• v1.1: Локальная предфильтрация базовых системных команд без обращения к LLM и вынос конфигурации в отдельный модуль.
• v2.0: Нативный Android-клиент и локальная активация по ключевому слову (Wake-Word).
