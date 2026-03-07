# Prisma Authentication with NestJS

A simple authentication API built with NestJS, Prisma, and PostgreSQL.

---

## Tech Stack

- **NestJS** - Backend framework
- **Prisma** - ORM
- **PostgreSQL** - Database (Cloud)
- **JWT** - Authentication
- **Bcrypt** - Password hashing

---

## Getting Started

### 1. Clone & Install

```bash
git clone <your-repo-url>
cd prisma-auth
npm install
```

### 2. Setup Environment

Create a `.env` file in the root folder:

```env
DATABASE_URL="postgresql://user:password@host:5432/dbname?sslmode=require"
JWT_SECRET="your_secret_key"
```

Generate JWT secret:
```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

### 3. Run Migrations

```bash
npx prisma migrate dev --name init
npx prisma generate
```

### 4. Start Server

```bash
npm run start:dev
```

Server runs at `http://localhost:3000`

---

## API Endpoints

### Register
```
POST /auth/register
```
```json
{
  "email": "test@gmail.com",
  "password": "123456"
}
```

### Login
```
POST /auth/login
```
```json
{
  "email": "test@gmail.com",
  "password": "123456"
}
```

### Get Current User (Protected)
```
GET /auth/me
Authorization: Bearer <access_token>
```

---

## Project Structure

```
src/
├── auth/
│   ├── dto/
│   │   ├── register.dto.ts
│   │   └── login.dto.ts
│   ├── auth.controller.ts
│   ├── auth.module.ts
│   ├── auth.service.ts
│   └── jwt.strategy.ts
├── prisma/
│   ├── prisma.module.ts
│   └── prisma.service.ts
├── app.module.ts
└── main.ts
```

---

## Copyright

M.Dalaxshan(Software Engineer : Agroventure (Pvt)Ltd / Lecturer : Skyup campus / Tech-Lead : Neon Labs(Pvt) Ltd )