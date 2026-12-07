# Hotel and Travel Booking System

A full stack Java web application for searching hotels, checking room availability, booking stays and travel packages, and managing everything from an admin dashboard.

## Tech Stack

| Layer    | Technology                                   |
|----------|----------------------------------------------|
| Frontend | React 18, Vite, Bootstrap 5                  |
| Backend  | Spring Boot 3, Java 17, Maven                |
| Database | MySQL                                        |
| Auth     | JWT (Bearer token)                           |

## Project Structure

```
hotel-travel-booking/
├── backend/     Spring Boot 3, Java 17, Maven  -> http://localhost:8080
└── frontend/    React 18 + Vite + Bootstrap 5  -> http://localhost:5173
```

## Features

- User registration and login
- Search hotels by city or name
- View hotel details, rooms and availability for given dates
- Browse travel packages
- Book a room or package, view your bookings, cancel your own booking
- Admin dashboard with all bookings
- Admin CRUD for hotels, rooms and packages

## Prerequisites

- Java 17
- Maven
- Node.js and npm
- MySQL (running)

## Getting Started

### 1. Database

Make sure MySQL is running. The database `hotel_booking_db` is created automatically (`createDatabaseIfNotExist=true`). You can also create it manually in MySQL Workbench:

```sql
CREATE DATABASE hotel_booking_db;
```

### 2. Run the Backend

1. Open `backend/src/main/resources/application.properties` and set `spring.datasource.password`.
2. Run:

```bash
cd backend
mvn spring-boot:run
```

Success looks like: `Started BackendApplication in ... seconds`.

On first start, the app adds sample data and a default admin account:

| Role  | Email           | Password  |
|-------|-----------------|-----------|
| Admin | admin@hotel.com | Admin@123 |

> Change the default admin password before deploying anywhere public.

### 3. Run the Frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173

## REST API

Protected endpoints need this header (the token comes from the login response):

```
Authorization: Bearer <token>
```

### Public

| Method | URL                                                                    |
|--------|------------------------------------------------------------------------|
| POST   | `/api/auth/register`                                                   |
| POST   | `/api/auth/login`                                                      |
| GET    | `/api/hotels?city=&name=`                                              |
| GET    | `/api/hotels/{id}`                                                     |
| GET    | `/api/hotels/{id}/rooms`                                               |
| GET    | `/api/hotels/{id}/availability?checkIn=YYYY-MM-DD&checkOut=YYYY-MM-DD` |
| GET    | `/api/packages`                                                        |
| GET    | `/api/packages/{id}`                                                   |

### Logged-in User

| Method | URL                         | Description                |
|--------|-----------------------------|----------------------------|
| POST   | `/api/bookings`             | Create a booking           |
| GET    | `/api/bookings/my`          | View my bookings           |
| PUT    | `/api/bookings/{id}/cancel` | Cancel booking (owner only)|

### Admin

| Method          | URL                              | Description          |
|-----------------|----------------------------------|----------------------|
| GET             | `/api/admin/dashboard`           | Dashboard summary    |
| GET             | `/api/admin/bookings`            | All bookings         |
| POST            | `/api/admin/hotels`              | Add hotel            |
| PUT / DELETE    | `/api/admin/hotels/{id}`         | Update / delete hotel|
| POST            | `/api/admin/hotels/{id}/rooms`   | Add room to hotel    |
| PUT / DELETE    | `/api/admin/rooms/{id}`          | Update / delete room |
| POST            | `/api/admin/packages`            | Add package          |
| PUT / DELETE    | `/api/admin/packages/{id}`       | Update / delete package |

## Testing with Postman

1. `POST http://localhost:8080/api/auth/login` with JSON body:
   ```json
   { "email": "admin@hotel.com", "password": "Admin@123" }
   ```
2. Copy the `token` from the response.
3. `GET http://localhost:8080/api/admin/dashboard` -> Authorization tab -> Bearer Token -> paste the token.

## Push to GitHub

```bash
git init
git add .
git commit -m "Hotel and Travel Booking System"
git branch -M main
git remote add origin https://github.com/<your-username>/hotel-travel-booking.git
git push -u origin main
```

## Author

Your Name - [GitHub](https://github.com/<your-username>)
