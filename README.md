# PassGauge: Password Strength Analyzer

React + Tailwind CSS frontend, Spring Boot backend.

## Database (MySQL 8+)
The backend uses MySQL. Tables are created automatically on first start.

    # 1. Start MySQL, then (optional) create the database yourself:
    mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS password_analyzer CHARACTER SET utf8mb4;"
    # 2. Set your credentials (defaults: user root, password root, host localhost:3306)
    export DB_USER=root DB_PASSWORD=your_password

Optional overrides: DB_HOST, DB_PORT, DB_NAME.

## Run the backend (Java 17+, Maven)
    cd backend
    mvn spring-boot:run          # http://localhost:8080

## Run the frontend (Node 18+)
    cd frontend
    npm install
    npm run dev                  # http://localhost:5173 (proxies /api to :8080)

## Accounts
Register and log in at /register and /login. The API issues a signed JWT (24h) that the
frontend sends as `Authorization: Bearer ...`. Passwords are hashed with BCrypt.
Set a real secret before deploying: `export JWT_SECRET="a-random-string-of-32-or-more-characters"`.

## Privacy design
Passwords are analyzed and generated only in the browser. The API stores
score, label and length (History) and contact messages. It never receives a password.

## API
- POST /api/auth/register, POST /api/auth/login
- GET/PUT/DELETE /api/auth/me, PUT /api/auth/password   (JWT required)
- GET/POST/DELETE /api/history   (JWT required)
- POST /api/contact
