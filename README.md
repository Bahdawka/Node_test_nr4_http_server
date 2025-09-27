# Node.js HTTP Server / HTTP сервер на Node.js

## English

A basic HTTP server built using pure Node.js without external frameworks. The server handles GET and POST requests to defined routes, returns statically generated HTML pages for GET requests, and processes form data from POST requests.

### Features

- Built with pure Node.js (no external frameworks like Express)
- Handles GET requests to multiple routes
- Processes POST requests with form data
- Proper error handling (404, 400, 500)
- Security headers implementation
- Form data validation

### Installation and Setup

1. **Prerequisites**: Node.js (version 14 or higher)

2. **Clone the repository**:
   ```bash
   git clone <repository-url>
   ```

3. **Install dependencies** (for testing):
   ```bash
   npm install
   ```

4. **Run the server**:
   ```bash
   node src/server.mjs
   ```

5. **The server will start on port 3000**:
   ```
   Server is running on port 3000
   ```

### API Routes

#### GET Routes

| Route | Description | Response |
|-------|-------------|----------|
| `/` | Home page | HTML page with "Home" title and "Welcome to the Home Page" content |
| `/about` | About page | HTML page with "About" title and "Learn more about us" content |
| `/contact` | Contact page | HTML page with "Contact" title and "Get in touch" content |

**Example GET Request**:
```bash
curl http://localhost:3000/
```

**Example Response**:
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>Home</title>
  </head>
  <body>
    <h1>Home</h1>
    <p>Welcome to the Home Page</p>
  </body>
</html>
```

#### POST Routes

| Route | Description | Expected Data | Response |
|-------|-------------|---------------|----------|
| `/submit` | Form submission | `name` and `email` fields in `application/x-www-form-urlencoded` format | HTML confirmation page with submitted data |

**Example POST Request**:
```bash
curl -X POST http://localhost:3000/submit \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "name=John Doe&email=john@example.com"
```

**Example Response**:
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>Form Submitted</title>
  </head>
  <body>
    <h1>Form Submitted</h1>
    <p>Name: John Doe<br>Email: john@example.com</p>
  </body>
</html>
```

#### Error Handling

| Status Code | Description | When it occurs |
|-------------|-------------|----------------|
| 404 Not Found | Route not found | Accessing non-existent GET routes |
| 400 Bad Request | Invalid form data | POST to `/submit` with empty `name` or `email` |
| 405 Method Not Allowed | Method not supported | Using unsupported HTTP methods |
| 500 Internal Server Error | Server error | Unexpected server errors |

### Implementation Limitations

- **Maximum POST request size**: Limited by Node.js default (approximately 1MB)
- **Supported content types**: Only `application/x-www-form-urlencoded` for POST requests
- **No file upload support**: Server doesn't handle file uploads
- **No session management**: Stateless server with no session handling
- **Single-threaded**: Standard Node.js single-thread event loop
- **No HTTPS support**: HTTP only (port 3000)
- **No request rate limiting**: No built-in protection against spam requests
- **Basic validation**: Only checks for empty fields in form data

### Testing

Run the test suite:
```bash
npm test
```

Run tests in watch mode:
```bash
npm run test:watch
```

---

## Українська

Базовий HTTP сервер, побудований на чистому Node.js без зовнішніх фреймворків. Сервер обробляє GET і POST запити до визначених маршрутів, повертає статично генеровані HTML сторінки для GET запитів і обробляє дані форм з POST запитів.

### Можливості

- Побудований на чистому Node.js (без зовнішніх фреймворків як Express)
- Обробляє GET запити до кількох маршрутів
- Обробляє POST запити з даними форм
- Правильна обробка помилок (404, 400, 500)
- Реалізація заголовків безпеки
- Валідація даних форм

### Встановлення та налаштування

1. **Передумови**: Node.js (версія 14 або вище)

2. **Клонування репозиторію**:
   ```bash
   git clone <repository-url>
   ```

3. **Встановлення залежностей** (для тестування):
   ```bash
   npm install
   ```

4. **Запуск сервера**:
   ```bash
   node src/server.mjs
   ```

5. **Сервер запуститься на порті 3000**:
   ```
   Server is running on port 3000
   ```

### API Маршрути

#### GET Маршрути

| Маршрут | Опис | Відповідь |
|---------|------|-----------|
| `/` | Головна сторінка | HTML сторінка з заголовком "Home" та контентом "Welcome to the Home Page" |
| `/about` | Сторінка про нас | HTML сторінка з заголовком "About" та контентом "Learn more about us" |
| `/contact` | Сторінка контактів | HTML сторінка з заголовком "Contact" та контентом "Get in touch" |

**Приклад GET запиту**:
```bash
curl http://localhost:3000/
```

**Приклад відповіді**:
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>Home</title>
  </head>
  <body>
    <h1>Home</h1>
    <p>Welcome to the Home Page</p>
  </body>
</html>
```

#### POST Маршрути

| Маршрут | Опис | Очікувані дані | Відповідь |
|---------|------|----------------|-----------|
| `/submit` | Відправка форми | Поля `name` та `email` у форматі `application/x-www-form-urlencoded` | HTML сторінка підтвердження з відправленими даними |

**Приклад POST запиту**:
```bash
curl -X POST http://localhost:3000/submit \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "name=Іван Петренко&email=ivan@example.com"
```

**Приклад відповіді**:
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>Form Submitted</title>
  </head>
  <body>
    <h1>Form Submitted</h1>
    <p>Name: Іван Петренко<br>Email: ivan@example.com</p>
  </body>
</html>
```

#### Обробка помилок

| Код статусу | Опис | Коли виникає |
|-------------|------|--------------|
| 404 Not Found | Маршрут не знайдено | При доступі до неіснуючих GET маршрутів |
| 400 Bad Request | Некоректні дані форми | POST запит до `/submit` з порожніми полями `name` або `email` |
| 405 Method Not Allowed | Метод не підтримується | Використання непідтримуваних HTTP методів |
| 500 Internal Server Error | Помилка сервера | Непередбачені помилки сервера |

### Обмеження реалізації

- **Максимальний розмір POST запиту**: Обмежений стандартними налаштуваннями Node.js (приблизно 1МБ)
- **Підтримувані типи контенту**: Тільки `application/x-www-form-urlencoded` для POST запитів
- **Відсутність підтримки завантаження файлів**: Сервер не обробляє завантаження файлів
- **Відсутність управління сесіями**: Сервер без стану, без обробки сесій
- **Однопотоковість**: Стандартний однопотоковий цикл подій Node.js
- **Відсутність підтримки HTTPS**: Тільки HTTP (порт 3000)
- **Відсутність обмеження швидкості запитів**: Немає вбудованого захисту від спам-запитів
- **Базова валідація**: Перевіряє тільки порожні поля в даних форми

### Тестування

Запуск тестів:
```bash
npm test
```

Запуск тестів у режимі спостереження:
```bash
npm run test:watch
```