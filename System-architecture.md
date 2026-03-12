# System Architecture

## Architecture Diagram

```mermaid
graph TD
    subgraph Presentation["Presentation Layer (React)"]
        User[User Browser]
        Routes["Pages"]
    end

    subgraph API["API Layer (ASP.NET Core)"]
        Controllers["Controllers"]
        Auth["Session Auth"]
    end

    subgraph Business["Business Logic Layer"]
        Interfaces["Interfaces"]
        Services["Services"]
    end

    subgraph Data["Data Access Layer"]
        EF["Entity Framework Core"]
        Repo["DbContext"]
    end

    subgraph DB["Database Layer"]
        MySQL[(MySQL Database)]
        Tables["Tables"]
    end

    User -->|HTTP Requests| Routes
    Routes -->|REST API| API
    Controllers --> Auth
    Auth --> Business
    Interfaces -.->|implemented by| Services
    Services --> Data
    EF --> Repo
    Repo -->|SQL Queries| DB
    MySQL --- Tables
```

## Technology Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | React |
| **Backend** | ASP.NET Core Web API (C#) |
| **Architecture** | NLayer (Controller → Service → Repository) |
| **Authentication** | Session-based (Cookie Auth) |
| **Password Security** | BCrypt |
| **Database** | MySQL via Entity Framework Core |
| **Object Mapping** | AutoMapper |
| **Unit Testing** | xUnit / Moq |

## Frontend Routes

| Route | Description |
|-------|-------------|
| `/login` | User login |
| `/register` | New user registration |
| `/home` | Main page |
| `/recipe/:id` | Recipe detail page |
| `/polls` | All polls view |
| `/profile` | View and edit user profile |
| `/profile/:id` | View and edit user profile |
| `/mycollection` | View and add user's created recipes |

## Backend Details

### Authentication

Authentication is session-based using ASP.NET Core Cookie Authentication. Once a user logs in, a session cookie is issued and validated on subsequent requests.

### Password Security

Passwords are never stored in plain text. BCrypt is used to hash passwords before storing them, and to verify passwords on login.

### API Layer

The backend follows an NLayer architecture with three clear layers:

- **Controllers** — handle incoming HTTP requests and return responses
- **Services** — contain business logic, accessed through interfaces
- **Repositories** — handle all database access via Entity Framework Core and DbContext