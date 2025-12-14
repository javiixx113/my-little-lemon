# Little Lemon — Capstone (React)

Краткое описание
: Веб-приложение — форма бронирования столиков ресторана Little Lemon. Реализовано на React (Create React App). Включена клиентская валидация, базовые тесты и CI.

Требования
- Node.js >= 18
- npm >= 8

Установка и запуск
1. Клонировать репозиторий:
   git clone <ваш-репозиторий-url>
2. Перейти в папку проекта:
   cd little-lemon-capstone
3. Установить зависимости:
   npm install
4. Запустить локально:
   npm start
5. Открыть http://localhost:3000

Тесты
- Запустить все тесты:
  npm test

Что реализовано
- Компонент BookingForm с валидацией (имя, email, дата, время, количество гостей).
- Доступность: метки, aria-invalid, aria-live для уведомлений.
- Модульные тесты (React Testing Library).
- GitHub Actions workflow для запуска тестов.

Как использовать как шаблон
- Скопируйте файлы и адаптируйте стили/поля под ваш проект.
- Для production: npm run build

Контакты
- Автор: your-username
- Issues/PR приветствуются.
``` ````

После того как вы скопируете эти файлы в локальную папку, выполните:
- git init
- git add .
- git commit -m "Initial Little Lemon capstone"
- Создать репозиторий на GitHub и push (git remote add origin ...; git push -u origin main)

Полезные публичные примеры и ресурсы (Вариант C)
- React Hook Form (высокая производительность форм): https://react-hook-form.com/
- React Testing Library — примеры и руководство: https://testing-library.com/docs/react-testing-library/intro
- Пример простого проекта с формой (шаблон): https://github.com/testing-library/react-testing-library-examples
- Lighthouse (аудит доступности/производительности): https://developers.google.com/web/tools/lighthouse
- axe DevTools (a11y): https://www.deque.com/axe/

Что дальше я могу сделать для вас
- Подготовить zip с этими файлами или прямо сгенерировать репозиторий (если дадите имя и укажете, хотите ли публичный репозиторий — я помогу с инструкциями push).
- Сгенерировать дополнительные тесты, улучшить UI/стили или добавить пример E2E теста (Cypress).
- Провести быстрый a11y-аудит вашего уже существующего репозитория (пришлите ссылку).

Скажите, хотите ли, чтобы я:
1) Сгенерировал zip/архив с этими файлами, или
2) Подсказал команды для создания репозитория и push в GitHub, или
3) Сразу добавил ещё тесты/улучшения?