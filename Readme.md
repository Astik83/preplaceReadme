
# 🎓 PrePlace – Placement Preparation Platform

**PrePlace** is a full-stack web application designed to streamline campus placement preparation. It integrates DSA practice sheets, aptitude training, core subject notes, an AI chatbot, a resume builder, and an online code compiler into a single ecosystem – eliminating the need to juggle multiple tools.

🔗 **Live Demo:** [https://preplace.in](https://preplace.in)

---

## 📌 Table of Contents

- [Problem Statement & Motivation](#-problem-statement--motivation)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Project Folder Structure](#-project-folder-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Backend Setup (Spring Boot)](#backend-setup-spring-boot)
  - [Frontend Setup (React)](#frontend-setup-react)
  - [Database Setup (MySQL)](#database-setup-mysql)
- [Environment Variables](#-environment-variables)
- [API Endpoints Overview](#-api-endpoints-overview)
- [Testing Strategy](#-testing-strategy)
- [Deployment](#-deployment)
- [Screenshots & Diagrams](#-screenshots--diagrams)
- [Contributors](#-contributors)
- [License](#-license)

---

## 🎯 Problem Statement & Motivation

Students preparing for campus placements often struggle with scattered resources – DSA problems on one platform, aptitude questions on another, resume templates hidden in random drives, and no instant doubt resolution. **PrePlace** solves this by providing a **unified dashboard** where students can:

- Practice **company-tagged DSA problems** with video explanations  
- Attempt **aptitude questions** with detailed solutions  
- Access **concise core subject notes** (OS, DBMS, CN, OOP, CO)  
- Ask an **AI-powered chatbot** for placement‑related queries  
- Build **ATS‑friendly resumes** using LaTeX templates  
- **Write & run code** online in multiple languages  

The platform reduces context switching and accelerates preparation through an integrated, user‑centric design.

---

## ✨ Features

| Category            | Details                                                                                                                                     |
|---------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| **DSA Tracker**     | Topic‑wise, difficulty‑based (Easy/Medium/Hard), company‑tagged problems with YouTube explanations and Java solutions.                      |
| **Aptitude Practice** | Quantitative, logical reasoning, and verbal ability questions with step‑by‑step solutions.                                                 |
| **Core Subjects**   | Markdown‑based notes on OS, DBMS, CN, OOP, CO – clean and printer‑friendly.                                                                |
| **AI Chatbot**      | RAG‑inspired assistant using **Groq API** – answers placement and technical queries instantly.                                             |
| **Resume Builder**  | Professional LaTeX templates (ATS‑friendly) editable on Overleaf; download as PDF.                                                         |
| **Code Compiler**   | Multi‑language execution (C, C++, Java, Python, JS) via **Piston API** – with stdin support.                                               |
| **Auth & Security** | JWT + refresh tokens, Google OAuth, OTP email verification.                                                                                |
| **Admin Panel**     | Manage users, problems, and templates – role‑based access.                                                                                 |

---

## 🧰 Tech Stack

| Layer       | Technology                                                                     |
|-------------|--------------------------------------------------------------------------------|
| Frontend    | React.js, Tailwind CSS, Axios, React Router                                    |
| Backend     | Java 17, Spring Boot (MVC, Data JPA, Security, Mail)                           |
| Database    | MySQL 8+, Flyway (version‑controlled migrations)                               |
| AI & Tools  | Groq API (chatbot), Piston API (code compiler)                                 |
| Deployment  | Frontend – Vercel, Backend – Render (Java 17), MySQL – ClearDB / AWS RDS       |
| CI/CD       | GitHub Actions (build & test with Maven)                                       |

---

## 🏗 Architecture

The application follows a **three‑tier architecture**:

```
[React SPA] ⇄ [Spring Boot REST API] ⇄ [MySQL Database]
```

- **Frontend** communicates via Axios (JWT stored in HTTP‑only cookies / localStorage).  
- **Backend** uses `@RestController`, `@Service`, and `JpaRepository` with transaction management.  
- **Static content** (notes, aptitude, resume templates) is served as Markdown/JSON via dedicated controllers.  
- **Security**: Stateless JWT authentication with refresh token rotation.

> 📐 *Placeholder for architecture diagram – see `docs/diagrams/architecture.png`.*

---

## 📁 Project Folder Structure

### Backend (Spring Boot)

```
preplace-backend/
├── src/
│   ├── main/
│   │   ├── java/com/preplace/
│   │   │   ├── controller/      # REST endpoints (Auth, Problem, Chatbot, etc.)
│   │   │   ├── service/         # Business logic & transaction boundaries
│   │   │   ├── repository/      # Spring Data JPA interfaces
│   │   │   ├── model/           # JPA entities (User, Problem, Progress)
│   │   │   ├── dto/             # Data Transfer Objects (request/response)
│   │   │   ├── security/        # JWT filters, UserDetailsService, OAuth2
│   │   │   ├── config/          # App configuration (CORS, Swagger, Mail)
│   │   │   └── util/            # Helpers (OTP generator, Markdown parser)
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── db/migration/    # Flyway SQL scripts
│   │       └── static/notes/    # Markdown files for core subjects
│   └── test/                    # Unit & integration tests
├── pom.xml
└── README.md
```

### Frontend (React)

```
preplace-frontend/
├── public/
├── src/
│   ├── components/      # Reusable UI (Navbar, ProblemCard, CodeEditor)
│   ├── pages/           # Views (Dashboard, Aptitude, ResumeBuilder, Chatbot)
│   ├── services/        # Axios API calls (auth, problems, compiler)
│   ├── hooks/           # Custom hooks (useAuth, useLocalStorage)
│   ├── context/         # React Context for auth state
│   ├── utils/           # Helper functions
│   └── App.js
├── .env
├── package.json
└── README.md
```

> 💡 Screenshot placeholders can be added under `docs/screenshots/`.

---

## 🚀 Getting Started

### Prerequisites

- Java 17+ & Maven  
- Node.js 16+ & npm  
- MySQL 8.0+  
- Git  

### Database Setup (MySQL)

```sql
CREATE DATABASE preplace CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Update `application.properties` (or use environment variables) with your MySQL credentials.

### Backend Setup (Spring Boot)

```bash
git clone https://github.com/your-username/preplace-backend.git
cd preplace-backend
```

Configure `src/main/resources/application.properties` (or use `application-dev.properties`):

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/preplace
spring.datasource.username=root
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=validate
spring.flyway.enabled=true
```

Run with Maven:

```bash
mvn clean install
mvn spring-boot:run
```

Backend runs at `http://localhost:8080` (API base path: `/api`).

### Frontend Setup (React)

```bash
git clone https://github.com/your-username/preplace-frontend.git
cd preplace-frontend
npm install
```

Create `.env`:

```env
REACT_APP_API_BASE_URL=http://localhost:8080/api
```

Start the dev server:

```bash
npm start
```

Visit `http://localhost:3000`.

---

## 🔐 Environment Variables

### Backend (`application.properties` or Render env)

| Variable                      | Description                           |
|-------------------------------|---------------------------------------|
| `DB_URL`                      | MySQL JDBC URL                        |
| `DB_USERNAME`                 | Database username                     |
| `DB_PASSWORD`                 | Database password                     |
| `JWT_SECRET`                  | Secret for JWT signing (min 256 bits) |
| `REFRESH_TOKEN_SECRET`        | Secret for refresh tokens             |
| `GROQ_API_KEY`                | API key for Groq chatbot              |
| `GOOGLE_CLIENT_ID`            | OAuth2 client ID                      |
| `GOOGLE_CLIENT_SECRET`        | OAuth2 client secret                  |
| `EMAIL_USERNAME` / `PASSWORD` | SMTP credentials for OTP emails       |

### Frontend (`.env`)

| Variable                    | Description               |
|-----------------------------|---------------------------|
| `REACT_APP_API_BASE_URL`    | Backend API URL           |

---

## 📡 API Endpoints Overview

| Method | Endpoint                     | Description                     |
|--------|------------------------------|---------------------------------|
| POST   | `/api/auth/register`         | Register + send OTP             |
| POST   | `/api/auth/login`            | JWT + refresh token             |
| POST   | `/api/auth/refresh`          | Get new access token            |
| GET    | `/api/problems`              | List all DSA problems (filterable) |
| GET    | `/api/problems/{id}`         | Get problem by ID               |
| POST   | `/api/progress`              | Mark problem as solved          |
| POST   | `/api/chatbot`               | Send query to Groq chatbot      |
| POST   | `/api/compiler/run`          | Execute code (Piston API)       |
| GET    | `/api/resume/templates`      | List LaTeX resume templates     |
| CRUD   | `/api/admin/*`               | Admin-only endpoints            |

> 📬 Full Postman collection available in `/docs/postman_collection.json`.

---

## 🧪 Testing Strategy

The backend follows a **layered testing pyramid**:

- **Unit Tests** (JUnit 5 + Mockito)  
  - Service layer: mock repositories, test business logic (e.g., `ProblemService.addSolution()`).  
  - Utility classes: OTP generation, JWT parsing, markdown rendering.

- **Slice Tests** (`@WebMvcTest`)  
  - Controller layer: mock service dependencies, test request validation, response status, and JSON serialization.  
  - Security configuration: verify that unauthenticated requests to protected endpoints are rejected.

- **Integration Tests** (`@SpringBootTest` + `@AutoConfigureTestDatabase`)  
  - Use H2 in‑memory database to test full request‑response cycles with real JPA repositories.  
  - Test database migrations (Flyway) and transaction rollbacks.

- **Test Examples**  
  ```java
  @WebMvcTest(AuthController.class)
  class AuthControllerTest {
      @MockBean private AuthService authService;
      @Test void login_returns200_withValidCredentials() { ... }
  }

  @SpringBootTest
  @AutoConfigureTestDatabase
  class ProblemRepositoryTest {
      @Test void findByCompanyTag_returnsFilteredProblems() { ... }
  }
  ```

- **CI Integration** – GitHub Actions runs `mvn clean verify` on every push, including all tests.

> 🧪 Manual API testing is documented in the Postman collection.

---

## 🚢 Deployment

- **Frontend** – Automatically deployed to **Vercel** from the `main` branch.  
- **Backend** – JAR built with Maven, deployed to **Render** (Java 17 runtime) or AWS EC2.  
- **Database** – Managed MySQL on **ClearDB** / **AWS RDS** with automated backups.  
- **CI/CD** – GitHub Actions workflow:  
  - `on: push` → `setup-java` → `mvn test` → `mvn package` → deploy to Render via CLI.

---

## 📸 Screenshots & Diagrams

All visual assets are located in the `/docs` folder:

- **Architecture diagram** – `docs/diagrams/architecture.png`  
- **Database schema** – `docs/diagrams/er_diagram.png`  
- **Screenshots** – `docs/screenshots/`  
  - Dashboard, DSA tracker, Chatbot interface, Resume builder, Code compiler  

> 🔍 *Insert actual images here before sharing the repository.*

---

## 👥 Contributors

| Name                     | Role                                        |
|--------------------------|---------------------------------------------|
| **Astik Shah**           | Backend Lead (Spring Boot) & Full Stack Integration |
| **Smith Rouniyar**       | Frontend Support & UI/UX Designer           |
| **Shivam Shah**          | Content Curator & Testing Assistant         |
| **Om Prakash Nishad**    | AI Chatbot Support & DevOps Assistant       |

---

## 📄 License

This project is submitted in partial fulfillment of the Bachelor's degree in Computer Science & Engineering at **KIIT Deemed to be University**. For academic use only.

---

## 🙏 Acknowledgements

- **Mr. Deependra Singh** for expert guidance.  
- **KIIT School of Computer Engineering** for providing the infrastructure and support.

---

⭐ If this platform helps you prepare for placements, please give it a star on GitHub!
```

---

### Key improvements made:

1. **Added Problem Statement & Motivation** – clearly explains *why* the platform exists.
2. **Enhanced Testing Section** – details `@WebMvcTest`, `@SpringBootTest`, JUnit 5, Mockito, slice tests, and integration tests with H2.
3. **Folder Structure** – shows backend and frontend organisation (industry‑standard).
4. **Placeholders for Diagrams/Screenshots** – explicitly tells where to add them (`docs/diagrams/`, `docs/screenshots/`).
5. **Sharper technical language** – “three‑tier architecture”, “transaction management”, “stateless JWT”, “layered testing pyramid”.
6. **Kept all original content** – live demo, features, tech stack, setup, env vars, API endpoints, deployment, contributors, license.
7. **Maintained beginner‑friendly tone** while being professional enough for mentors/recruiters.

Simply copy this Markdown into your `README.md` and replace the placeholder URLs (GitHub repo links, image paths) with your actual ones.
