# 🔐 Golang API with JWT Authentication

Simple and clean REST API built with Golang featuring JWT authentication, built with Gin framework, GORM, and PostgreSQL.

## ✨ Features

- 🔒 **JWT Authentication** - Secure token-based authentication
- 🔐 **Password Hashing** - Bcrypt for secure password storage
- 🛡️ **Protected Routes** - Middleware for route protection
- 📊 **PostgreSQL Database** - Reliable data storage with GORM
- ⚡ **Gin Framework** - Fast HTTP web framework
- 🌐 **CORS Support** - Ready for frontend integration
- ✅ **Input Validation** - Request validation with Gin binding

## 🛠️ Tech Stack

- **Go 1.21+**
- **Gin** - Web framework
- **GORM** - ORM library
- **PostgreSQL** - Database
- **JWT (golang-jwt/jwt)** - Authentication
- **Bcrypt** - Password hashing

## 📁 Project Structure

```
.
├── cmd/
│   ├── migrate/
│   │   └── main.go          # Database migration
│   └── server/
│       └── main.go          # Server entry point
├── internal/
│   ├── database/
│   │   └── connection.go    # Database connection
│   ├── handlers/
│   │   └── auth.go          # Auth handlers
│   ├── middleware/
│   │   └── auth.go          # JWT middleware
│   └── models/
│       ├── user.go          # User model
│       ├── category.go      # Category model
│       └── transaction.go   # Transaction model
├── pkg/
│   └── utils/
│       ├── jwt.go           # JWT utilities
│       └── password.go      # Password utilities
├── .env.example
├── go.mod
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Go 1.21 or higher
- PostgreSQL 14 or higher

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/jhesayaa/golang-api-with-jwt.git
cd golang-api-with-jwt
```

2. **Install dependencies**

```bash
go mod download
```

3. **Setup environment variables**

```bash
cp .env.example .env
```

Edit `.env` with your database credentials:

```env
# Database
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=your_password
DB_NAME=jwt_api_db
DB_SSLMODE=disable

# Server
PORT=8080

# JWT
JWT_SECRET=your-secret-key-change-this-in-production
```

4. **Create database**

```bash
createdb jwt_api_db
```

Or using psql:

```sql
CREATE DATABASE jwt_api_db;
```

5. **Run migrations**

```bash
go run cmd/migrate/main.go
```

6. **Start the server**

```bash
go run cmd/server/main.go
```

Server will run on `http://localhost:8080`

## 📚 API Endpoints

### Public Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | Health check |
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login user |

### Protected Endpoints (Requires JWT Token)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/me` | Get current user |

## 🔑 API Usage Examples

### Register User

```bash
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "password123"
  }'
```

**Response:**

```json
{
  "user": {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com",
    "created_at": "2025-11-23T12:00:00Z"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Login

```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "password123"
  }'
```

**Response:**

```json
{
  "user": {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com",
    "created_at": "2025-11-23T12:00:00Z"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Get Current User (Protected)

```bash
curl http://localhost:8080/api/me \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

**Response:**

```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john@example.com",
  "created_at": "2025-11-23T12:00:00Z"
}
```

## 🔒 Authentication Flow

1. **Register/Login** → Receive JWT token
2. **Store token** → Client stores the token (localStorage, cookie, etc.)
3. **Send token** → Include token in `Authorization: Bearer <token>` header
4. **Access protected routes** → Server validates token and grants access

## 🧪 Testing

You can test the API using:

- **Thunder Client** (VS Code extension)
- **Postman**
- **cURL**
- **HTTPie**

## 🛡️ Security Features

- ✅ Password hashing with bcrypt
- ✅ JWT token with expiration (24 hours)
- ✅ Protected routes with middleware
- ✅ Input validation
- ✅ CORS configuration
- ✅ Environment variables for sensitive data

## 📝 License

MIT License - feel free to use this project for learning purposes.

## 👤 Author

**Jeje**
- GitHub: [@jhesayaa](https://github.com/jhesayaa)
- Location: Semarang, Indonesia

## 🙏 Acknowledgments

- Built with [Gin](https://github.com/gin-gonic/gin)
- ORM with [GORM](https://gorm.io/)
- JWT with [golang-jwt](https://github.com/golang-jwt/jwt)

---

⭐ **Star this repo** if you find it helpful!