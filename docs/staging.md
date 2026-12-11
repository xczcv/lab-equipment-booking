# Перевірка PR і staging

## Локальні докази

- Навмисно некоректний subject дав код 1. Додавання коміту з коректним subject у той самий діапазон теж дало код 1. `scripts/check-commits.js` перевіряє кожен коміт PR, крім merge-комітів. [Перший прогін](../evidence/lab04-ci-local.txt) · [Перевірка діапазону](../evidence/lab04-ci-format-drill.txt)
- Для демонстрації червоного й зеленого CI використовуйте помилку форматування в коміті з коректним subject. Локально обидва subjects пройшли перевірку діапазону. `make check` впав на неформатованому файлі й пройшов після окремого виправного коміту. [Локальний прогін](../evidence/lab04-ci-format-drill.txt)
- `make container-check` збирає образ із SHA HEAD, створює одноразову PostgreSQL, перевіряє 503 від `/ready` без індексів, застосовує індекси окремою командою та звіряє 200, SHA в `/version` і статус Docker. [Контейнерний прогін](../evidence/lab04-container.txt)

## GitHub після дозволу на публікацію

1. Після появи workflow на GitHub створіть тимчасову гілку `test/ci-format-gate` від чистої бази, яка вже містить цей workflow. Увімкніть обов’язковий PR для `main` і required check `quality`, використовуючи назву з GitHub. Приберіть обхід для облікових записів, на яких демонструється gate.
2. Створіть тестовий коміт з неформатованим файлом і коректним subject. Одноразовий параметр `core.hooksPath` дозволяє саме цьому тестовому коміту дійти до CI.

   ```sh
   printf '%s\n' 'export const ciFormatProbe={enabled:true}' > ci-format-probe.js
   git add ci-format-probe.js
   git -c core.hooksPath=/dev/null commit -m "test: introduce an intentional CI formatting error"
   ```

3. Після погодження опублікуйте негативний коміт і відкрийте демонстраційний PR. Для цього одного push пропустіть локальний `pre-push`, який також виконує форматтер. Після виправлення наступний push виконується зі звичайним hook.

   ```sh
   git -c core.hooksPath=/dev/null push -u origin test/ci-format-gate
   ```

   Збережіть URL червоного check `quality`, SHA його head і стан merge gate в інтерфейсі GitHub.

4. Виправте форматування окремим комітом і після погодженого push у той самий PR зафіксуйте зелений `quality` та стан gate. Після демонстрації закрийте тестовий PR без merge.

   ```sh
   npm exec -- prettier --write ci-format-probe.js
   git add ci-format-probe.js
   git commit -m "test: fix the intentional CI formatting error"
   ```

GitHub checks і merge gate очікують перевірки на опублікованому PR.

## Ручний запуск на Render

11.12.2026 [Render запустив контейнер](https://dashboard.render.com/web/srv-dce66dl6e07s73dj9phg/deploys/dep-dce678i9lscs73em1k0g) з гілки `feature/booking-labs`. [Коміт на GitHub](https://github.com/xczcv/lab-equipment-booking/commit/7d8b30c28aee8cb68284ddcc50a6ef099de868be) та [`GET /version`](https://lab-equipment-booking-staging.onrender.com/version) збіглися (`7d8b30c28aee8cb68284ddcc50a6ef099de868be`). [`GET /ready`](https://lab-equipment-booking-staging.onrender.com/ready) повернув HTTP 200 і `{"status":"ready"}`.

На безплатному тарифі контейнер виконує `node dist/maintenance/migrate.js all`, потім `node dist/maintenance/seed.js 2027-01-08` і запускає API. [Blueprint](../render.yaml) описує платний варіант з окремою командою перед розгортанням. На поточному стенді індекси створюються під час запуску. Тривале створення індексу може затримати готовність сервісу.

Сервіс і PostgreSQL 17.12 розміщено у Франкфурті. Зовнішні підключення до БД закриті. Термін дії безплатної бази спливає 10.01.2027. Під час перевірки [слотів на 08.01.2027](https://lab-equipment-booking-staging.onrender.com/equipment/1/slots?date=2027-01-08) повторний запит із тим самим ключем повернув початкове бронювання. Після скасування слот знову з’явився в списку.

## Автоматичне розгортання з main

1. Для середовища GitHub `staging` 11.12.2026 підтверджено єдине правило розгортання з гілки `main`. Для [workflow](../.github/workflows/quality.yml) потрібні секрет `RENDER_API_KEY` і змінні `RENDER_SERVICE_ID` та `STAGING_URL`. Рядок підключення до БД стенда залишається в Render.
2. Коли код застосунку з’явиться в `main`, звірте гілку сервісу в Render. Залиште Auto-Deploy вимкненим, щоб розгортання запускав лише успішний `quality` через завдання `staging`.
3. Після злиття збережіть посилання на обидва завдання й запис Render. Перевірте HTTP 200 від `/ready` і точний SHA коміту `main` у `/version`.
4. Узгодьте зміни схеми зі старою активною версією за схемою expand/contract. Великі індекси готуйте окремо до розгортання. Після перерваного `CREATE INDEX CONCURRENTLY` перевірте `pg_index` і підготуйте відновлення невалідного індексу перед повтором. Застосовані міграційні файли залишайте сталими.
