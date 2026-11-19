# SistemCheck – Commercial Risk Evaluator for SMEs

## Project Description

SistemCheck is a web application and REST API that helps small and medium-sized businesses (SMEs) decide whether
to sell on credit to a new customer or supplier. Given a CUIT/CUIL (Argentine tax ID), it queries the Central
Bank of Argentina's Debtor Registry (BCRA *Central de Deudores*) in real time and returns a traffic-light risk
assessment.

It was developed as the final project for the course **Programación de Aplicaciones Distribuidas** (Distributed
Application Programming), fourth year of Information Systems Engineering at UTN.

## Main Features

**Risk Evaluation**

* Real-time query of the BCRA Debtor Registry by CUIT/CUIL
* Traffic-light result based on the worst credit situation reported by any financial entity
* Debt breakdown by entity, total debt in pesos and rejected checks
* CUIT/CUIL validation, including the check digit

| Worst situation reported | Traffic light | Result |
| --- | --- | --- |
| 1 – up to date or less than 31 days late | Green | APROBADO (approved) |
| 2 – 31 to 90 days late | Yellow | PRECAUCIÓN (caution) |
| No debts reported | Yellow | PRECAUCIÓN (caution) |
| 3 or higher – high risk or uncollectible | Red | RECHAZADO (rejected) |

**Web Portal**

* SME user registration and login
* Evaluation form with a detailed report
* History of each user's queries

**REST API**

* Public endpoint for other systems to integrate with
* Consistent JSON responses and errors in the ProblemDetails standard (RFC 7807)
* Rate limiting: 60 requests per minute per IP
* Interactive documentation with Swagger

**Caching and Persistence**

* 24-hour cache of BCRA reports stored in MySQL, implemented with the **Decorator** design pattern
* Faster responses, fewer calls to the BCRA, and cached results still available if the BCRA is down
* Entity Framework Core migrations that create the database schema on startup

## Technologies Used

**Backend**

* C# with .NET 10 – Language and runtime
* ASP.NET Core Web API – REST API
* Entity Framework Core – ORM and migrations
* MySQL 8 – Relational database
* HttpClient – Consumption of the BCRA public API
* Swagger (Swashbuckle) – API documentation

**Frontend**

* Razor Pages – Server-side rendered pages
* Bootstrap 5 – Styles and layout

**Tools**

* Docker Compose – MySQL container for local setup
* xUnit – Automated tests (37 test cases)
* Cloudflare Tunnel – Exposing the local API to other networks during integration tests

## Design Pattern: Decorator

The 24-hour cache was implemented with the Decorator pattern, which adds behavior to a class by wrapping it,
without modifying it.

| Role | Class | Responsibility |
| --- | --- | --- |
| Component | `IFuenteInformes` | Interface for retrieving a report |
| Concrete component | `BcraApiClient` | Queries the BCRA API |
| Decorator | `FuenteInformesConCache` | Checks the `InformesCacheados` table and, if there is no report from the last 24 hours, delegates to the BCRA client and stores the result |
| Client | `EvaluacionService` | Requests the report without knowing whether a cache exists |

## Code Management

The project used a Git workflow with three branches:

* `dev` – Active development
* `testing` – Integration and testing
* `master` – Stable version

Changes were promoted from `dev` to `testing` and then to `master` through pull requests.

## Learning Objectives

This project allowed hands-on practice with:

1. **ASP.NET Core**
   * Razor Pages and Web API in the same application
   * Dependency injection and middleware
   * Cookie authentication
2. **Entity Framework Core**
   * Entity modeling and relationships
   * Code-first migrations
3. **Communication Between Applications**
   * Consuming an external REST API with HttpClient
   * Exposing a documented REST API for other systems
4. **Layered Architecture and Design Patterns**
   * Separation of presentation, services, domain and data
   * Decorator pattern applied to caching
   * Testable, isolated business rules

## Project Structure

```
sistemcheck/
├── src/
│   └── SistemCheck.Web/
│       ├── Api/              # REST API controller
│       ├── Datos/            # DbContext, entities and migrations
│       ├── Dominio/          # Business rules: CUIT validation and traffic light
│       ├── Pages/            # Razor Pages: evaluation, history and accounts
│       ├── Servicios/        # Use case, BCRA client and cache decorator
│       ├── wwwroot/          # Static files (CSS, Bootstrap)
│       ├── Program.cs        # App entry point and dependency injection
│       └── appsettings.json  # Configuration
│
├── tests/
│   └── SistemCheck.Tests/    # xUnit tests
│
├── docker-compose.yml        # MySQL container for local setup
├── INSTRUCCIONES.txt         # Step-by-step setup guide (in Spanish)
├── .env.example              # Optional settings template
├── SistemCheck.sln           # Solution file
└── README.md                 # Project documentation
```

## Database

| Table | Content |
| --- | --- |
| `Usuarios` | SME accounts, with hashed passwords |
| `Consultas` | Query history, one row per evaluation |
| `InformesCacheados` | Latest BCRA report per CUIT and when it was retrieved |

## API Endpoints

**Risk Evaluation (public, no authentication)**

```
GET    /api/evaluacion/{cuit}     → Get the risk report for a CUIT/CUIL
```

| Status code | Meaning |
| --- | --- |
| 200 | Report with the traffic-light result |
| 400 | Invalid CUIT/CUIL |
| 429 | More than 60 requests per minute from the same IP |
| 503 | The BCRA did not respond or limited requests |
| 500 | Unexpected error, without internal details |

**Documentation**

```
GET    /swagger                   → Swagger UI
GET    /swagger/v1/swagger.json   → OpenAPI document
```

**Web Portal**

```
GET    /                          → Evaluation form (requires login)
POST   /                          → Evaluate a CUIT/CUIL
GET    /Historial                 → Query history (requires login)
GET    /Cuenta/Registrarse        → Registration form
POST   /Cuenta/Registrarse        → Create an account
GET    /Cuenta/Ingresar           → Login form
POST   /Cuenta/Ingresar           → Log in
POST   /Cuenta/Salir              → Log out
```

## Getting Started

**Requirements:** [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) and
[Docker Desktop](https://www.docker.com/products/docker-desktop/).

1. Clone the Repository

```
git clone https://github.com/facundomoya/sistemcheck.git
cd sistemcheck
```

2. Start the Database

With Docker Desktop running, start the MySQL container. The database is created automatically.

```
docker compose up -d --wait
```

3. Run the Application

The tables are created automatically on the first run through migrations.

```
dotnet run --project src/SistemCheck.Web
```

4. Open the Application

* Web portal: http://localhost:5252
* API documentation: http://localhost:5252/swagger

**Optional: use your own MySQL server.** Copy `.env.example` to `.env`, uncomment the
`ConnectionStrings__Default` line and fill in your credentials. In that case, step 2 is not needed.

**Run the tests** (no database or internet connection required):

```
dotnet test
```

## Development Team

This project was developed by **Facundo Moya**, **Ignacio David Sanchez Konicek** and **Manuel Ronald Parada**,
students of **Information Systems Engineering** at the **Universidad Tecnológica Nacional - Facultad Regional
Tucumán (UTN-FRT)**, for the final presentation of the course Programación de Aplicaciones Distribuidas, a
fourth-year elective course of the degree.

## Project Status

Finished ✔️
Development has been completed.
