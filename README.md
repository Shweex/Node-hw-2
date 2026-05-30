# Дошка оголошень

Веб-застосунок для перегляду, пошуку, створення та видалення оголошень. Побудований на Express, EJS та Prisma (SQLite).

## Функціонал

- Головна сторінка зі списком оголошень, пошуком, сортуванням та пагінацією (10 на сторінку)
- Детальний перегляд оголошення з можливістю видалення (DELETE через fetch)
- Форма створення оголошення з серверною валідацією
- Сторінки помилок 404 та 500

## Встановлення

```bash
npm install
npx prisma migrate dev --name init
npm start
```

Сервер запуститься на [http://localhost:3000](http://localhost:3000).

## Структура

```
├── app.js              # Express сервер та маршрути
├── prisma/schema.prisma
├── public/styles.css
└── views/              # EJS шаблони
```

## Prisma Studio

```bash
npx prisma studio
```
