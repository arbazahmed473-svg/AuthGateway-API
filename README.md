# AuthGateway API

A **JWT authentication microservice** with ASP.NET Core Identity, refresh tokens, and role-based authorization.

## Features

- User registration and login
- JWT access tokens + refresh token rotation
- ASP.NET Core Identity with EF Core
- Role-based access (`User`, `Admin`)
- Protected profile endpoint
- Admin-only dashboard endpoint
- Swagger with Bearer auth

## Quick Start

```bash
dotnet restore
dotnet run --project AuthGateway.API
```

## Demo Credentials

| Role | Email | Password |
|------|-------|----------|
| Admin | `admin@authgateway.local` | `Admin@12345` |

## API Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/register` | No | Register new user |
| POST | `/api/auth/login` | No | Login and get tokens |
| POST | `/api/auth/refresh` | No | Refresh access token |
| GET | `/api/auth/profile` | Bearer | Get current user profile |
| GET | `/api/admin/dashboard` | Admin | Admin-only endpoint |

## Sample Login

```json
POST /api/auth/login
{
  "email": "admin@authgateway.local",
  "password": "Admin@12345"
}
```

## Tech Stack

- ASP.NET Core 8
- ASP.NET Core Identity
- JWT Bearer Authentication
- Entity Framework Core + SQLite

## License

MIT
