# BookApp - Microservices Book Management System

A modern, full-stack book management application built with a microservices architecture. This project demonstrates a complete enterprise-grade application with separate services for authentication, CRUD operations, API gateway routing, and a modern React frontend.

## 🏗️ Architecture Overview

BookApp is composed of four main services that work together to provide a complete book management solution:

```
┌─────────────────────────────────────────────────────────┐
│                    Client Browser                       │
│                  (React Frontend)                       │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│                   API Gateway                           │
│              (Ocelot - Port 5000)                       │
│         Routes requests to services                     │
└──────────┬──────────────────────┬───────────────────────┘
           │                      │
           ▼                      ▼
┌──────────────────────┐  ┌──────────────────────┐
│  Auth Service        │  │  CRUD Service        │
│  (Port 5001)         │  │  (Port 5002)         │
│  - Registration      │  │  - Book Management   │
│  - Login/OAuth       │  │  - PDF Export        │
│  - JWT Tokens        │  │  - Excel Import      │
└──────────────────────┘  └──────────────────────┘
           │                      │
           └──────────┬───────────┘
                      ▼
              ┌──────────────┐
              │   Database   │
              │  SQL Server  │
              └──────────────┘
```

## 📦 Services

### 1. BookCrud (Frontend)
**Technology**: React, TypeScript, Vite, Tailwind CSS, shadcn/ui  
**Port**: 8080  
**Location**: `/BookCrud`

Modern single-page application providing the user interface for book management.

**Features**:
- 📚 Book CRUD operations (Create, Read, Update, Delete)
- 🔐 Dual authentication (Email/Password and Google OAuth)
- 📊 Excel file import for bulk data
- 📄 PDF export of book collections
- 🎨 Responsive UI with Tailwind CSS

[📖 Frontend Documentation](./BookCrud/README.md)

### 2. Authentication Service
**Technology**: ASP.NET Core, Entity Framework Core  
**Port**: 5001  
**Location**: `/Authenthication-Service-Basic`

Handles all authentication and authorization operations.

**Features**:
- User registration and login
- JWT token generation and refresh
- Google OAuth integration
- Password hashing with security best practices
- Email verification (OTP)
- Role-based access control

[📖 Auth Service Documentation](./Authenthication-Service-Basic/README.md)

### 3. CRUD Service
**Technology**: ASP.NET Core, Entity Framework Core  
**Port**: 5002  
**Location**: `/Crud-Services`

Manages all book-related data operations.

**Features**:
- RESTful API for book management
- JWT-based authorization
- PDF generation from book data
- Excel file parsing and import
- Database migrations with EF Core

[📖 CRUD Service Documentation](./Crud-Services/README.md)

### 4. API Gateway
**Technology**: ASP.NET Core, Ocelot  
**Port**: 5000  
**Location**: `/Api-GateWay-MicroServices`

Single entry point that routes requests to appropriate microservices.

**Features**:
- Request routing and aggregation
- JWT token validation
- Load balancing support
- Centralized logging
- CORS configuration

[📖 API Gateway Documentation](./Api-GateWay-MicroServices/Readme.md)

## 🚀 Getting Started

### Prerequisites

Before running the application, ensure you have the following installed:

- **Node.js** (v18 or higher) - for the React frontend
- **.NET SDK** (version 8 or later) - for backend services
- **SQL Server** (Express edition works for development)
- **Visual Studio 2022** or VS Code with C# extension
- **Git** for version control

### Quick Start Guide

#### 1. Clone the Repository

```bash
git clone https://github.com/sivavithu/BookApp.git
cd BookApp
```

#### 2. Set Up the Database

Ensure SQL Server is running and update connection strings in each service's configuration.

#### 3. Start Backend Services

**Terminal 1 - Authentication Service:**
```bash
cd Authenthication-Service-Basic/AuthServiceOAuth

# Configure secrets (see Auth Service README)
dotnet user-secrets set "AppSettings:Key" "your-secure-key-minimum-64-characters"
dotnet user-secrets set "AppSettings:issuer" "loginapp"
dotnet user-secrets set "AppSettings:Audience" "myAwesomeAudience"
dotnet user-secrets set "ConnectionStrings:UserDatabase" "your-connection-string"

# Run migrations and start
dotnet ef database update
dotnet run
```

**Terminal 2 - CRUD Service:**
```bash
cd Crud-Services/CrudServices

# Configure secrets (see CRUD Service README)
dotnet user-secrets set "AppSettings:Key" "your-secure-key-minimum-64-characters"
dotnet user-secrets set "AppSettings:issuer" "loginapp"
dotnet user-secrets set "AppSettings:Audience" "myAwesomeAudience"
dotnet user-secrets set "ConnectionStrings:BookDatabase" "your-connection-string"

# Run migrations and start
dotnet ef database update
dotnet run
```

**Terminal 3 - API Gateway:**
```bash
cd Api-GateWay-MicroServices/ApiGateway

# Configure secrets (see API Gateway README)
dotnet user-secrets set "AppSettings:Key" "your-secure-key-minimum-64-characters"
dotnet user-secrets set "AppSettings:issuer" "loginapp"
dotnet user-secrets set "AppSettings:Audience" "myAwesomeAudience"

dotnet run
```

#### 4. Start Frontend

**Terminal 4 - React Frontend:**
```bash
cd BookCrud

# Copy and configure environment variables
cp .env.example .env
# Edit .env with your Google OAuth Client ID and API URL

# Install and run
npm install
npm run dev
```

#### 5. Access the Application

- **Frontend**: http://localhost:8080
- **API Gateway**: http://localhost:5000
- **Auth Service**: http://localhost:5001 (accessed via gateway)
- **CRUD Service**: http://localhost:5002 (accessed via gateway)

## 🔧 Configuration

### Environment Variables

Each service requires specific configuration. See individual README files for detailed instructions:

- **Frontend**: Google OAuth Client ID, API URL
- **Backend Services**: JWT secrets, database connections, email SMTP (for Auth)

### Security Best Practices

⚠️ **IMPORTANT**: Never commit secrets to version control!

- Use .NET User Secrets for local development
- Use environment variables or secret managers for production
- Rotate JWT keys regularly
- Use different credentials for each environment

## 📚 API Documentation

Once all services are running, you can test the APIs:

### Authentication Endpoints (via Gateway)
- `POST /auth/register` - Register a new user
- `POST /auth/login` - Login with credentials
- `POST /auth/refresh-token` - Refresh JWT token
- `POST /auth/google-login` - Login with Google OAuth

### Book Management Endpoints (via Gateway)
- `GET /api/books` - Get all books (requires JWT)
- `POST /api/books` - Create a new book (requires JWT)
- `PUT /api/books/{id}` - Update a book (requires JWT)
- `DELETE /api/books/{id}` - Delete a book (requires JWT, Admin role)
- `POST /api/books/import` - Import books from Excel (requires JWT)
- `GET /api/books/export-pdf` - Export books as PDF (requires JWT)

## 🏃 Development Workflow

1. **Backend Development**: Make changes to .NET services, test with Postman or Swagger
2. **Frontend Development**: Run `npm run dev` for hot reload
3. **Database Changes**: Use EF Core migrations (`dotnet ef migrations add <name>`)
4. **Testing**: Each service can be tested independently

## 🐳 Docker Support

Each service includes a Dockerfile for containerization. To run with Docker:

```bash
# Example for CRUD Service
cd Crud-Services
docker build -t bookapp-crud .
docker run -p 5002:5002 bookapp-crud
```

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see individual service LICENSE files for details.

## 🌟 Acknowledgments

- Built with ASP.NET Core, React, and modern web technologies
- Uses Ocelot for API Gateway
- JWT authentication pattern
- Microservices architecture principles

## 📞 Support

For detailed setup instructions, troubleshooting, and advanced configuration, please refer to the individual service README files:

- [Frontend Setup](./BookCrud/README.md)
- [Authentication Service](./Authenthication-Service-Basic/README.md)
- [CRUD Service](./Crud-Services/README.md)
- [API Gateway](./Api-GateWay-MicroServices/Readme.md)

---

**Happy Coding! 🚀**
