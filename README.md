# Irvas Windows Landing

Одностраничный сайт для компании «Ирвас окна».  
Проект содержит готовую вёрстку и интерактив на JavaScript: модальные окна, калькулятор, формы с отправкой данных, табы, таймер акции и просмотр изображений.

## Project Description

Приложение позволяет:
- переключать блоки контента через табы
- открывать/закрывать модальные окна (в т.ч. автопоказ по таймеру)
- проходить шаги калькулятора (сбор параметров в общий state)
- отправлять данные через формы
- отображать таймер до дедлайна акции
- открывать изображения в режиме просмотра

### Architecture

Весь интерактив разбит на модули:

- modals — открытие/закрытие попапов, блокировка скролла, закрытие по оверлею, автопоказ
- tabs — универсальная логика табов
- changeModalState — сбор данных калькулятора в общий объект состояния
- forms — отправка форм + очистка полей + сообщения loading/success/failure
- timer — обратный отсчёт до указанной даты

## Tech Stack

- HTML5 / CSS3
- JavaScript (ES6 modules)
- Gulp
- Webpack + Babel
- BrowserSync (локальный dev-сервер + live reload)
- jQuery
- Slick Carousel
- Bootstrap
- Animate.css

## Installation & Run

- Клонировать репозиторий:
bash
git clone https://github.com/username/irvas-windows-landing.git
cd irvas-windows-landing

- Установить зависимости:
npm install

- Запуск в режиме разработки (Gulp + BrowserSync):
npm run dev

- Production-сборка в dist/:
npm run build

## Purpose of the Project

Проект создан для практики:

- модульного JS (ES6 import/export)
- типового интерактива лендинга (модалки, табы, формы, таймер)
- сборки фронтенда через Gulp/Webpack/Babel
- интеграции сторонних библиотек (Slick, jQuery)

## Author

Anna Kolovertnykh

Frontend Developer

GitHub: https://github.com/annarats