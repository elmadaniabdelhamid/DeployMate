# 🚀 Ready-to-use CI/CD Solution

A comprehensive web application that automates the generation and deployment of CI/CD pipelines for GitHub repositories. This solution simplifies the DevOps workflow by providing an intuitive interface to create, preview, and deploy Continuous Integration and Continuous Deployment configurations.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Technologies](#technologies)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [API Documentation](#api-documentation)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

This project aims to democratize DevOps practices by providing a user-friendly platform that automatically generates customized CI/CD workflows. Users can authenticate with GitHub, select their repositories, and generate production-ready pipelines with just a few clicks.

### Key Benefits

- **Time-Saving**: Reduce pipeline setup time from hours to minutes
- **Best Practices**: Pre-configured templates following industry standards
- **User-Friendly**: No DevOps expertise required
- **Flexible**: Support for multiple project types (Node.js, Maven, Gradle)
- **Automated**: Direct integration with GitHub Actions
- **Docker Support**: Automatic Docker Compose generation for deployments

## ✨ Features

### 🔐 Authentication
- GitHub OAuth 2.0 integration
- Secure session management
- Token-based authentication

### 📊 Repository Management
- Browse and select GitHub repositories
- Repository analysis and project type detection
- Real-time repository synchronization

### ⚙️ CI Workflow Generation
- Automatic detection of project type (Node.js, Maven, Gradle)
- Customizable build and test configurations
- Docker image building and pushing
- Preview workflows before deployment
- One-click push to GitHub repository

### 🚀 CD Workflow Generation
- Automated deployment pipeline creation
- SSH-based VM deployment
- Docker Compose orchestration
- Secure secrets management
- Environment-specific configurations
- Prerequisite validation (CI workflow check)

### 🐳 Docker Compose Management
- Automatic Docker Compose file generation
- Multi-service support (frontend, backend, database)
- Production-ready configurations
- Network and volume management

### 📝 History & Tracking
- Complete workflow generation history
- Deployment status tracking
- Commit hash references
- Rollback capabilities

## 🏗️ Architecture

```
┌─────────────────┐
│   React UI      │
│   (Frontend)    │
└────────┬────────┘
         │
         │ REST API
         │
┌────────▼────────┐
│  Spring Boot    │
│   (Backend)     │
└────────┬────────┘
         │
         ├──────────┐
         │          │
┌────────▼──────┐  │
│  PostgreSQL   │  │
│   Database    │  │
└───────────────┘  │
                   │
         ┌─────────▼─────────┐
         │   GitHub API      │
         │   Integration     │
         └───────────────────┘
```

## 🛠️ Technologies

### Backend
- **Framework**: Spring Boot 3.5.3
- **Language**: Java 17
- **Database**: PostgreSQL
- **ORM**: Spring Data JPA / Hibernate
- **Security**: Spring Security + OAuth2
- **Session**: Spring Session JDBC
- **API Integration**: GitHub API (org.kohsuke:github-api)
- **Build Tool**: Maven

### Frontend
- **Framework**: React 18
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **Routing**: React Router
- **HTTP Client**: Axios
- **Code Highlighting**: Prism.js

### DevOps & Infrastructure
- **Containerization**: Docker & Docker Compose
- **CI/CD**: GitHub Actions
- **Version Control**: Git

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

- **Java 17** or higher
- **Node.js 18** or higher
- **Docker** and **Docker Compose**
- **PostgreSQL 15** or higher
- **Git**
- **GitHub Account** with a configured OAuth App

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/elmadaniabdelhamid/Ready-to-use-CI_CD-solution.git
cd Ready-to-use-CI_CD-solution
```

### 2. GitHub OAuth Configuration

1. Go to GitHub Settings → Developer settings → OAuth Apps
2. Click "New OAuth App"
3. Fill in the details:
   - **Application name**: Your app name
   - **Homepage URL**: `http://localhost:5173`
   - **Authorization callback URL**: `http://localhost:8080/login/oauth2/code/github`
4. Save the **Client ID** and **Client Secret**

### 3. Backend Configuration

Create `backend/src/main/resources/application-local.properties`:

```properties
# Database Configuration
spring.datasource.url=jdbc:postgresql://localhost:5432/cicd_db
spring.datasource.username=your_db_username
spring.datasource.password=your_db_password

# GitHub OAuth Configuration
spring.security.oauth2.client.registration.github.client-id=YOUR_GITHUB_CLIENT_ID
spring.security.oauth2.client.registration.github.client-secret=YOUR_GITHUB_CLIENT_SECRET
spring.security.oauth2.client.registration.github.scope=repo,user,workflow

# Server Configuration
server.port=8080
frontend.url=http://localhost:5173

# Session Configuration
spring.session.store-type=jdbc
spring.session.jdbc.initialize-schema=always
```

### 4. Database Setup

```bash
# Create PostgreSQL database
createdb cicd_db

# Or using psql
psql -U postgres
CREATE DATABASE cicd_db;
\q
```

### 5. Run with Docker Compose (Recommended)

```bash
# Build and start all services
docker-compose up --build

# Or in detached mode
docker-compose up -d --build
```

The application will be available at:
- **Frontend**: http://localhost:5173
- **Backend**: http://localhost:8080

### 6. Manual Setup (Alternative)

**Backend:**
```bash
cd backend
./mvnw clean install
./mvnw spring-boot:run
```

**Frontend:**
```bash
cd frontend
npm install
npm run dev
```

## ⚙️ Configuration

### Environment Variables

**Backend** (`application.properties`):
- `spring.datasource.url` - Database connection URL
- `spring.datasource.username` - Database username
- `spring.datasource.password` - Database password
- `spring.security.oauth2.client.registration.github.client-id` - GitHub OAuth Client ID
- `spring.security.oauth2.client.registration.github.client-secret` - GitHub OAuth Client Secret
- `frontend.url` - Frontend URL for CORS configuration

**Frontend** (`.env`):
```env
VITE_API_URL=http://localhost:8080
```

## 📖 Usage

### 1. Login
- Navigate to `http://localhost:5173`
- Click "Login with GitHub"
- Authorize the application

### 2. Select Repository
- Browse your GitHub repositories
- Click "Select" on the repository you want to configure

### 3. Generate CI Workflow
- Go to "CI Generation" page
- Select repository and project type
- Click "Preview" to see the generated workflow
- Click "Push" to commit to GitHub

### 4. Generate CD Workflow
- Go to "CD Generation" page
- Select repository (must have CI workflow)
- Preview the deployment pipeline
- Configure VM credentials in GitHub Secrets
- Push to deploy

### 5. View History
- Check "History" page for all generated workflows
- View commit details and status
- Access workflow files directly

## 📁 Project Structure

```
Ready-to-use-CI_CD-solution/
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/demo/
│   │   │   │   ├── config/          # Security & CORS configuration
│   │   │   │   ├── controller/      # REST API controllers
│   │   │   │   ├── model/           # JPA entities
│   │   │   │   ├── repository/      # Data access layer
│   │   │   │   ├── service/         # Business logic
│   │   │   │   └── DemoApplication.java
│   │   │   └── resources/
│   │   │       ├── templates/       # CI/CD workflow templates
│   │   │       └── application.properties
│   │   └── test/                    # Unit tests
│   ├── Dockerfile
│   └── pom.xml
├── frontend/
│   ├── src/
│   │   ├── components/              # React components
│   │   ├── context/                 # React context (Auth)
│   │   ├── pages/                   # Page components
│   │   ├── services/                # API services
│   │   ├── store/                   # State management
│   │   └── main.jsx
│   ├── Dockerfile
│   ├── package.json
│   └── vite.config.js
├── docker-compose.yml
└── README.md
```

## 📡 API Documentation

### Authentication Endpoints
- `GET /oauth2/authorization/github` - Initiate GitHub OAuth
- `GET /login/oauth2/code/github` - OAuth callback
- `POST /logout` - Logout user

### Repository Endpoints
- `GET /api/repositories` - Get all user repositories
- `GET /api/repositories/selected` - Get selected repositories
- `POST /api/repositories/{repoId}/select` - Select repository

### CI Workflow Endpoints
- `POST /api/ci-workflow/preview?repoId={id}` - Preview CI workflow
- `POST /api/ci-workflow/apply?repoId={id}` - Generate and push CI workflow
- `GET /api/ci-workflows` - Get all CI workflows

### CD Workflow Endpoints
- `POST /api/cd-workflow/preview?repoId={id}` - Preview CD workflow
- `POST /api/cd-workflow/apply?repoId={id}&force={boolean}` - Generate CD workflow
- `GET /api/cd-workflows` - Get all CD workflows

### Docker Compose Endpoints
- `POST /api/workflows/compose/prod/preview` - Preview Docker Compose
- `POST /api/workflows/compose/prod/apply` - Generate and push Docker Compose

### History Endpoints
- `GET /api/history/workflows` - Get workflow generation history

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Authors

- **Abdelhamid El Madani** - [elmadaniabdelhamid](https://github.com/elmadaniabdelhamid)

## 🙏 Acknowledgments

- Spring Boot community for excellent documentation
- React community for powerful frontend tools
- GitHub API for seamless integration
- All contributors who have helped with this project

## 📞 Contact

For any questions or support, please open an issue on GitHub or contact:
- Email: your.email@example.com
- GitHub: [@elmadaniabdelhamid](https://github.com/elmadaniabdelhamid)

---

⭐ If you find this project helpful, please give it a star!
