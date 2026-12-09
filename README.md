# 🏠 Дарья Иванова — дизайнер без шаблонов

> Лендинг дизайнера интерьера: эстетика плюс рабочие чертежи, а не красивая картинка.

**Задача:** снять три главных страха клиента («не впишется», «переделают ремонт», «чужая картинка») и записать его на консультацию.
**Для кого:** владельцы квартир и загородных домов, которые планируют ремонт и выбирают дизайнера.
**Что получилось:**
- Секции-боли клиента, а рядом — что предлагается вместо них (планировка, электрика, чертежи ArchiCAD, цвет)
- Портфолио из трёх кейсов с описанием решений и галереями на WebP
- Этапы работы: консультация → планировка → концепция → рабочая документация
- Форма записи на бесплатную первую консультацию с валидацией полей
- Lightbox для проектов, мобильное меню, параллакс и мягкие анимации

[![Демо](https://img.shields.io/badge/💚_Демо-Открыть-8ee6a8?style=flat-square)](https://dzdariya.github.io/daria-landing/)
[![GitHub](https://img.shields.io/badge/📦_Исходники-GitHub-cccccc?style=flat-square)](https://github.com/DzDariya/daria-landing)
[![Stack](https://img.shields.io/badge/Стек-HTML--CSS--JS-b8a4e0?style=flat-square)](https://github.com/DzDariya/daria-landing)

## 📸 Как выглядит

<a href="https://dzdariya.github.io/daria-landing/"><img src="assets/preview.png" alt="Дарья Иванова — сайт дизайнера интерьера" width="100%"></a>

## ✨ Возможности
- Один длинный лендинг: обо мне, услуги, портфолио, этапы, контакты
- Форма заявки уходит на `/api/request` (Netlify Function) в Telegram
- Оптимизированные изображения WebP, адаптив под мобильные
- Контакты в подвале: телефон и Telegram @darya_f_ivanova

## 🚀 Как открыть
- **Онлайн:** https://dzdariya.github.io/daria-landing/ — ничего устанавливать не нужно.

## 🔧 Для разработчиков
HTML/CSS/JS без сборщиков: `index.html`, `styles.css`, `script.js`, `assets/`, `server.mjs`, `netlify/functions/request.mjs`.
Откройте `index.html` в браузере, либо `node server.mjs` → http://localhost:3000 (форма шлёт заявки в Telegram).
Подробности по запуску и деплою — в [docs/TECHNICAL.md](docs/TECHNICAL.md).
