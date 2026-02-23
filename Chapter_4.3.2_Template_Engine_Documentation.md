# Chapter 4.3.2 - Template Engine Architecture and Dynamic Pipeline Generation

## 4.3.2.1 Core Template Engine Design

The template engine represents the heart of the automation system, responsible for transforming technology stack detection results into production-ready infrastructure configuration files. Built using Spring Boot and Java, the engine implements a sophisticated multi-layered architecture that ensures flexibility, maintainability, and accuracy in code generation.

### Template Rendering Mechanism

At its foundation, the system employs a custom-built `TemplateRenderer` component that implements a placeholder-based substitution algorithm. The renderer operates on YAML templates stored in the application's classpath (`backend/src/main/resources/templates/CI/`), each optimized for specific technology stacks:

- **maven-ci-docker.yml**: For Spring Boot applications built with Maven
- **gradle-ci-docker.yml**: For Spring Boot applications using Gradle
- **node-ci-docker.yml**: For Node.js/React applications managed with npm

The rendering process utilizes a map-based replacement strategy where template placeholders (formatted as `{{variableName}}`) are dynamically substituted with runtime values extracted from the stack analysis phase. This approach ensures that each generated pipeline is precisely tailored to the project's technical requirements, including Java version, working directory, Docker registry, and build context.

**Key replacements include:**
- `{{javaVersion}}`: Detected Java version (e.g., "17", "21")
- `{{workingDirectory}}`: Service-specific working directory within the repository
- `{{registry}}`: Container registry URL (default: ghcr.io for GitHub Container Registry)
- `{{imageName}}`: Fully qualified image name derived from repository structure
- `{{dockerfilePath}}`: Computed path to the Dockerfile within the project
- `{{dockerContext}}`: Docker build context relative to the repository root

---

## 4.3.2.2 Dockerfile Generation Strategy

The `DockerfileGenerationService` implements a multi-stage Docker build strategy tailored to each detected stack. The service analyzes the `StackAnalysis` data structure to determine the appropriate Dockerfile template:

### For Maven Projects:
```dockerfile
# Multi-stage build optimizing layer caching
FROM maven:3.9.6-eclipse-temurin-{version} AS build
WORKDIR /src
COPY . .
RUN mvn -B -DskipTests clean package

FROM eclipse-temurin:{version}-jre
WORKDIR /app
COPY --from=build /src/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java","-jar","/app/app.jar"]
```

### For Gradle Projects:
```dockerfile
FROM gradle:8.7.0-jdk{version} AS build
WORKDIR /src
COPY . .
RUN gradle build -x test --no-daemon

FROM eclipse-temurin:{version}-jre
WORKDIR /app
COPY --from=build /src/build/libs/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java","-jar","/app/app.jar"]
```

### For Node.js Projects:
```dockerfile
FROM node:{version}-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
EXPOSE 3000
CMD ["npm","start"]
```

The generation logic intelligently normalizes working directories, handles version detection, and implements fallback mechanisms for missing metadata. For Node.js projects, the system parses version strings (e.g., "20.x", "lts/*") to select appropriate base images.

---

## 4.3.2.3 Containerization Planning and Strategy Selection

The `ContainerizationService` orchestrates the decision-making process for Dockerfile generation versus reuse. For each service detected in the repository, the system:

1. **Checks for existing Dockerfiles** using the GitHub API to read file contents from the target repository
2. **Analyzes Dockerfile validity** by examining whether existing files are production-ready
3. **Determines generation necessity** through a `shouldGenerateDockerfile` flag
4. **Computes optimal Docker build context** relative to monorepo structure

The service returns a `ContainerPlan` object encapsulating:
- **dockerfilePath**: Computed file path (e.g., "backend/Dockerfile", "frontend/Dockerfile")
- **dockerContext**: Build context for multi-service projects
- **imageName**: Container image identifier following naming conventions
- **registry**: Target registry (GitHub Container Registry, Docker Hub, etc.)
- **shouldGenerateDockerfile**: Boolean flag indicating whether generation is required
- **existingDockerfileContent**: Content of pre-existing Dockerfile (if found)
- **generatedDockerfileContent**: Newly generated Dockerfile content (if needed)

---

## 4.3.2.4 CI/CD Pipeline Configuration

The generated GitHub Actions workflows implement industry best practices for continuous integration:

### 1. Trigger Configuration
Automatic execution on push to main branch and pull request events

### 2. Multi-Stage Execution:
- **Checkout**: Repository code retrieval
- **Environment Setup**: Java/Node.js version configuration using official GitHub Actions
- **Dependency Caching**: Maven/npm cache optimization to reduce build times
- **Testing**: Automated unit test execution with appropriate test frameworks
- **Build**: Artifact compilation (JAR for Java, bundled assets for Node.js)
- **Docker Authentication**: Secure login to GitHub Container Registry using GitHub token
- **Image Building**: Docker image construction with metadata tagging
- **Conditional Push**: Image push only for main branch commits, preventing unnecessary registry pollution

### 3. Security Features:
- Token-based authentication with GitHub Container Registry
- Permission scoping (read for contents, write for packages)
- Automated metadata extraction using docker/metadata-action

---

## 4.3.2.5 GitHub Integration and File Deployment

The `GitHubService` manages bidirectional communication with GitHub repositories using the Kohsuke GitHub API library. The service implements:

### Validation Layer:
- OAuth token permission verification (repo/public_repo scopes)
- Push permission validation for target repositories
- Branch existence checking before file operations

### File Strategy Engine:
The system supports three file handling strategies configurable per deployment:
- **CREATE_ONLY**: Prevents overwriting existing files, suitable for initial setup
- **UPDATE_IF_EXISTS**: Modifies existing workflows while preserving manual customizations
- **FORCE_UPDATE**: Overwrites files unconditionally, used for standardization

### Retry Mechanism:
Implements exponential backoff with up to 3 retry attempts to handle transient GitHub API failures, ensuring reliable deployment even under network instability.

### Directory Management:
Automatically creates the `.github/workflows/` directory structure if absent, ensuring workflows are correctly placed for GitHub Actions discovery.

---

## 4.3.2.6 Multi-Service Architecture Support

For monorepo and multi-service architectures, the system implements parallel plan generation:

1. **Service Iteration**: Processes each detected service independently
2. **Path Isolation**: Computes service-specific working directories and Dockerfile paths
3. **Plan Aggregation**: Consolidates individual `ContainerPlan` objects into a unified response
4. **Readiness Assessment**: Determines CI pipeline readiness based on Dockerfile availability across all services

The frontend receives an array of enriched plans, each containing:
```json
{
  "workingDirectory": "backend",
  "dockerfilePath": "backend/Dockerfile",
  "shouldGenerateDockerfile": false,
  "previewDockerfileContent": "...",
  "previewSource": "existing",
  "registry": "ghcr.io",
  "imageName": "username/repo/backend",
  "dockerContext": "backend"
}
```

---

## 4.3.2.7 Frontend Preview and User Confirmation

The React-based frontend (`DockerfilePreview.jsx`, `CiPreview.jsx`) provides:

1. **Syntax-Highlighted Preview**: Monaco Editor integration for code review with Docker and YAML syntax highlighting
2. **Diff Visualization**: Comparison between existing and generated configurations
3. **Service Selection**: Multi-service support with individual service enable/disable controls
4. **Strategy Configuration**: User-selectable deployment strategies (Create Only, Update, Force Update)
5. **Real-time Validation**: API-based validation before GitHub push operations

The user interface displays metadata cards showing:
- Detected technology stack
- Build tool and version
- Container registry target
- Working directory structure
- Generated vs. existing file status

---

## Screenshots to Include for Chapter 4.3.2

### 1. Template Files Structure (Backend)
Screenshot showing `backend/src/main/resources/templates/CI/` directory with all YAML templates
- Illustrates the template storage organization
- Shows the different stack-specific templates available

### 2. Stack Analysis Results (JSON Response)
API response from `/api/analyze` showing detected `StackAnalysis` object with all metadata
- Demonstrates the data structure passed to the template engine
- Shows detected versions, build tools, and working directories

### 3. Dockerfile Preview Interface
Frontend view showing generated Dockerfile with syntax highlighting
- Metadata cards displaying stack info (Java version, Maven, working directory)
- Service selection UI for multi-service projects
- Demonstrates the user experience before pushing to GitHub

### 4. CI Pipeline Preview Interface
GitHub Actions YAML preview with highlighted placeholders replaced
- Registry and image name configuration display
- Strategy selector dropdown (Create Only / Update / Force Update)
- Shows the final workflow that will be deployed

### 5. GitHub Integration Success
Success toast notification after workflow push
- GitHub repository showing newly created `.github/workflows/` files
- Commit history showing automated commits from the application
- Proves the end-to-end integration functionality

### 6. Multi-Service Architecture Handling
Side-by-side comparison of frontend and backend service configurations
- Service list component showing multiple detected services
- Individual ContainerPlan objects for each service
- Demonstrates monorepo support capabilities

### 7. Code Structure Diagram
Flowchart showing: Stack Detection → Template Selection → Rendering → GitHub Push
- Class diagram showing relationships between:
  - `TemplateRenderer`
  - `WorkflowTemplateService`
  - `DockerfileGenerationService`
  - `GitHubService`
- Illustrates the architectural design decisions

### 8. GitHub Actions Execution
Screenshot of GitHub Actions tab showing triggered workflow
- Successful build steps with green checkmarks
- Docker image pushed to GitHub Container Registry
- Validates that generated workflows execute correctly

---

## Technical Implementation Details

### Key Classes and Their Responsibilities

#### TemplateRenderer.java
```java
@Component
public class TemplateRenderer {
    public String renderTemplate(String templatePath, Map<String, String> replacements) throws IOException {
        InputStream inputStream = new ClassPathResource(templatePath).getInputStream();
        String template = new String(inputStream.readAllBytes(), StandardCharsets.UTF_8);
        
        for (Map.Entry<String, String> entry : replacements.entrySet()) {
            template = template.replace("{{" + entry.getKey() + "}}", entry.getValue());
        }
        
        return template;
    }
}
```
**Purpose**: Core rendering engine that performs placeholder substitution

#### WorkflowTemplateService.java
```java
@Service
public class WorkflowTemplateService {
    public String getTemplatePath(StackAnalysis info) {
        String tool = info.getBuildTool() == null ? "" : info.getBuildTool().toLowerCase();
        if ("maven".equals(tool))  return "templates/CI/maven-ci-docker.yml";
        if ("gradle".equals(tool)) return "templates/CI/gradle-ci-docker.yml";
        if ("npm".equals(tool))    return "templates/CI/node-ci-docker.yml";
        return "templates/ci/ci.yml";
    }
}
```
**Purpose**: Template selection logic based on detected build tools

#### DockerfileGenerationService.java
**Purpose**: Generates Dockerfile content dynamically based on stack analysis
- Implements multi-stage build patterns
- Handles version normalization
- Provides intelligent defaults for missing configurations

#### GitHubService.java
**Purpose**: Manages all GitHub API interactions
- File reading and writing operations
- Token validation and permission checking
- Retry logic for API failures
- Directory structure creation

#### ContainerizationService.java
**Purpose**: Orchestrates containerization decisions
- Determines whether to generate or reuse Dockerfiles
- Computes image names and registry configurations
- Manages Docker build context paths

---

## Data Flow Architecture

```
User Selects Repository
        ↓
Stack Detection Service analyzes repository structure
        ↓
StackAnalysis object created with:
    - stackType (Java/Node.js)
    - buildTool (Maven/Gradle/npm)
    - javaVersion / nodeVersion
    - workingDirectory
    - projectDetails
        ↓
ContainerizationService.plan() invoked
        ↓
    Checks for existing Dockerfile via GitHub API
        ↓
    IF exists → read content, mark shouldGenerateDockerfile=false
    IF missing → invoke DockerfileGenerationService
        ↓
DockerfileGenerationService.generate()
    - Selects appropriate template based on buildTool
    - Performs version normalization
    - Returns generated Dockerfile content
        ↓
ContainerPlan object returned to controller
        ↓
Frontend displays preview in CodeViewer
        ↓
User reviews and confirms
        ↓
Backend receives push request
        ↓
WorkflowTemplateService.getTemplatePath() selects CI template
        ↓
TemplateRenderer.renderTemplate() performs substitution
        ↓
GitHubService.pushWorkflowToGitHub()
    - Validates token permissions
    - Checks branch existence
    - Creates .github/workflows/ directory if needed
    - Applies file strategy (CREATE/UPDATE/FORCE)
    - Commits files to GitHub
        ↓
Success response returned to frontend
        ↓
Toast notification displayed to user
        ↓
GitHub Actions automatically triggered
        ↓
CI/CD pipeline executes:
    - Runs tests
    - Builds artifacts
    - Creates Docker image
    - Pushes to Container Registry
```

---

## Conclusion

This template engine implementation demonstrates a comprehensive approach to CI/CD automation, combining intelligent stack detection, flexible template rendering, and robust GitHub integration. The architecture supports both single-service and multi-service (monorepo) configurations, provides user-friendly preview interfaces, and ensures reliable deployment through validation layers and retry mechanisms.

The system successfully abstracts the complexity of DevOps configuration while maintaining flexibility for customization, representing a significant contribution to developer productivity and standardization of deployment workflows.

---

**Document Version**: 1.0  
**Last Updated**: December 27, 2025  
**Project**: Ready-to-use CI/CD Solution  
**Author**: PFA Internship Documentation
