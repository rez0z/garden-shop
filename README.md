# Зелёный двор — интернет-магазин садовых принадлежностей

Учебный проект: клиентская часть интернет-магазина на React. Данные о товарах и
категориях загружаются с готового backend (`telran-backend`), исходный код
которого не изменялся.

## Стек

- React 18 + Vite
- Redux Toolkit и React Redux — товары, категории и корзина
- React Router DOM — маршрутизация
- React Hook Form — формы заявки на скидку и оформления заказа
- CSS-модули для компонентов и общий `src/index.css`

## Структура проекта

```
src/
  api/client.js          — запросы к backend и построение ссылок на картинки
  store/                 — Redux-хранилище: products, categories, cart
  components/            — повторно используемые блоки
    Header/  Footer/  Layout/
    CategoryCard/  ProductCard/  CartItem/
    Filters/  DiscountForm/  OrderForm/
    Loader/  StatusMessage/
  pages/                 — страницы приложения
    HomePage/  CatalogPage/  ProductPage/  CartPage/  NotFoundPage/
  utils/format.js        — форматирование цены и расчёт скидки
  App.jsx                — маршруты
  main.jsx               — точка входа
  index.css              — общие стили и переменные
```

Каждый компонент и каждая страница лежат в собственной папке: `index.jsx`
(или `Component.jsx`) и `Component.module.css`, экспорт — через `index.js`.

## Запуск

1. Запустить backend из репозитория `telran-backend`:

```bash
npm install
npm run dev
```

Сервер поднимется на `http://localhost:3333`.

2. Установить зависимости и запустить клиент:

```bash
npm install
npm run dev
```

Приложение откроется на `http://localhost:5173`.

## Переменные окружения

Адрес API задаётся переменной `VITE_API_URL`. Если она не указана, используется
`http://localhost:3333`. Пример — в файле `.env.example`.

```
VITE_API_URL=http://localhost:3333
```

## Маршруты приложения

| Маршрут | Страница |
|---|---|
| `/` | Главная: баннер, категории, товары со скидкой, форма скидки, контакты |
| `/catalog` | Каталог всех товаров с фильтрами и сортировкой |
| `/catalog/:categoryId` | Товары выбранной категории |
| `/product/:id` | Страница товара |
| `/cart` | Корзина и оформление заказа |
| `*` | Страница 404 |

## Используемые эндпоинты backend

- `GET /categories/all` — все категории
- `GET /categories/:id` — категория и её товары
- `GET /products/all` — все товары
- `GET /products/:id` — один товар
- `POST /sale/send` — заявка на скидку
- `POST /order/send` — оформление заказа

## Сборка

```bash
npm run build
npm run preview
```
