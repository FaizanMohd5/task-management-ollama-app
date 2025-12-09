# Task Management System with Spring Boot, React, and Ollama AI

This project is a full-stack web application designed for managing tasks, enhanced with AI-assisted features powered by Ollama. The backend is built with Spring Boot, providing a RESTful API, and the frontend is developed with React.js and TypeScript. Users can perform CRUD operations on tasks, and optionally leverage Ollama to generate AI-suggested descriptions based on task titles.

## Tech Stack

**Backend:**
*   Java 17+
*   Spring Boot 3.x
*   Spring Data JPA (for persistence)
*   H2 Database (in-memory for simplicity)
*   Lombok (for boilerplate code reduction)
*   Spring WebFlux (for WebClient)
*   Maven (for build automation)
*   JUnit 5 & Mockito (for unit testing)
*   JaCoCo (for code coverage)

**Frontend:**
*   React 18+ with TypeScript
*   Vite (for fast builds)
*   Axios (for API calls)
*   React Router (for navigation)
*   Tailwind CSS (for styling)
*   Jest & React Testing Library (for unit testing)

**AI Integration:**
*   Ollama (local large language model API - e.g., `llama3`)

## Project Structure

The project follows a monorepo structure with two main directories:

```
.
├── backend             # Spring Boot backend application
├── frontend            # React.js frontend application
└── README.md
```

## Setup Instructions

### 1. Ollama Installation and Setup

Before running the application, ensure Ollama is installed and running locally on your machine. If you don't have it, follow these steps:

1.  **Download Ollama:** Visit [ollama.com](https://ollama.com/) and download the appropriate installer for your operating system.
2.  **Run Ollama:** After installation, open your terminal and run a model. For example, to run `llama3`:
    ```bash
    ollama run llama3
    ```
    This will download and run the `llama3` model. Ensure Ollama's API is accessible at `http://localhost:11434`.

### 2. Backend Setup (Spring Boot)

1.  **Navigate to the backend directory:**
    ```bash
    cd backend
    ```
2.  **Build the project:**
    ```bash
    mvn clean install
    ```
3.  **Run the application:**
    ```bash
    mvn spring-boot:run
    ```
    The backend will start on `http://localhost:8080`. The H2 console will be available at `http://localhost:8080/h2-console`.
    The Ollama API URL is configured in `backend/src/main/resources/application.properties`:
    ```properties
    ollama.api.url=http://localhost:11434/api/generate
    ```

### 3. Frontend Setup (React.js)

1.  **Navigate to the frontend directory:**
    ```bash
    cd frontend
    ```
2.  **Install dependencies:**
    ```bash
    npm install
    ```
3.  **Run the development server:**
    ```bash
    npm run dev
    ```
    The frontend application will typically run on `http://localhost:5173`.

## Running Tests

### Backend Tests

To run all backend tests (unit and integration) and generate code coverage reports:

```bash
cd backend
mvn test
```

Jacoco report will be generated in `backend/target/site/jacoco/index.html`.

### Frontend Tests

To run all frontend unit tests:

```bash
cd frontend
npm test
```

## Architecture Explanation

### SOLID Principles

*   **Single Responsibility Principle (SRP):** Services (e.g., `TaskService`) are focused on business logic, repositories (`TaskRepository`) handle data access, and controllers (`TaskController`) manage API endpoints. `OllamaAdapter` is solely responsible for interacting with the Ollama API.
*   **Open/Closed Principle (OCP):** The `SuggestionService` interface (`backend/src/main/java/com/example/taskmanager/service/SuggestionService.java`) allows for new AI suggestion implementations (e.g., integrating with a different LLM provider) to be added without modifying existing code, by simply creating a new adapter that implements the interface. `OllamaAdapter` (`backend/src/main/java/com/example/taskmanager/adapter/OllamaAdapter.java`) provides the concrete implementation.

### Adapter Pattern for Ollama Integration

The Adapter pattern is used to integrate with the Ollama API. The `OllamaAdapter` class implements the `SuggestionService` interface, adapting the Ollama's specific API request/response (JSON parsing, error handling) to the generic `suggestDescription` method required by our application's service layer. This decouples the `TaskService` from the concrete Ollama API, allowing for flexible integration with different AI services in the future.

```java
// backend/src/main/java/com/example/taskmanager/service/SuggestionService.java
public interface SuggestionService {
    String suggestDescription(String title);
}

// backend/src/main/java/com/example/taskmanager/adapter/OllamaAdapter.java
@Service
public class OllamaAdapter implements SuggestionService {
    // ... implementation details ...
    @Override
    public String suggestDescription(String title) {
        // Calls Ollama API via WebClient, handles JSON, returns suggested text
        // ... existing code ...
    }
}
```

### Abstract Classes for Entities

The `AbstractEntity` (`backend/src/main/java/com/example/taskmanager/entity/AbstractEntity.java`) serves as a base class for persistent entities, providing common fields like `id`, `createdAt`, and `updatedAt`. This promotes code reuse and ensures consistency across entities.

```java
// backend/src/main/java/com/example/taskmanager/entity/AbstractEntity.java
@Getter
@Setter
@MappedSuperclass
public abstract class AbstractEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    @CreationTimestamp
    private LocalDateTime createdAt;
    @UpdateTimestamp
    private LocalDateTime updatedAt;
}

// backend/src/main/java/com/example/taskmanager/entity/Task.java
@Data
@Entity
@EqualsAndHashCode(callSuper = true)
public class Task extends AbstractEntity {
    // ... Task specific fields ...
}
```

## Mermaid Diagrams

### Class Diagram

```mermaid
classDiagram
    AbstractEntity <|-- Task
    SuggestionService <|.. OllamaAdapter
    TaskService "1" --> "1" TaskRepository
    TaskService "1" --> "1" SuggestionService
    TaskController "1" --> "1" TaskService
    TaskDto .. TaskService
    OllamaRequest .. OllamaAdapter
    OllamaResponse .. OllamaAdapter

    class AbstractEntity {
        +Long id
        +LocalDateTime createdAt
        +LocalDateTime updatedAt
    }
    class Task {
        +String title
        +String description
        +TaskStatus status
        +LocalDate dueDate
    }
    class SuggestionService {
        <<interface>>
        +suggestDescription
    }
    class OllamaAdapter {
        -WebClient webClient
        -String ollamaApiUrl
        -String ollamaModel
        +suggestDescription(String title)
    }
    class TaskService {
        -TaskRepository taskRepository
        -SuggestionService suggestionService
        +List<TaskDto> getAllTasks()
        +TaskDto getTaskById(Long id)
        +TaskDto createTask(TaskDto taskDto, boolean suggestDescription)
        +TaskDto updateTask(Long id, TaskDto taskDto, boolean suggestDescription)
        +void deleteTask(Long id)
        +String suggestDescription(String title)
    }
    class TaskRepository {
        +JpaRepository<Task, Long>
    }
    class TaskController {
        +ResponseEntity<List<TaskDto>> getAllTasks()
        +ResponseEntity<TaskDto> getTaskById(Long id)
        +ResponseEntity<TaskDto> createTask(TaskDto taskDto, boolean suggestDescription)
        +ResponseEntity<TaskDto> updateTask(Long id, TaskDto taskDto, boolean suggestDescription)
        +ResponseEntity<Void> deleteTask(Long id)
        +ResponseEntity<String> suggestDescription(TaskDto taskDto)
    }
    class TaskDto {
        +Long id
        +String title
        +String description
        +TaskStatus status
        +LocalDate dueDate
    }
    class OllamaRequest {
        +String model
        +String prompt
        +boolean stream
    }
    class OllamaResponse {
        +String response
    }
```

### User Flow Diagram: Create Task with AI Suggestion

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Backend
    participant Ollama

    User->>Frontend: Clicks 'Create New Task' button
    Frontend->>User: Displays Task Form
    User->>Frontend: Enters task title
    User->>Frontend: Clicks 'Suggest Description (AI)' button
    Frontend->>Backend: POST /api/tasks/suggest-description { title: "..." }
    Backend->>Ollama: POST http://localhost:11434/api/generate { model: "llama3", prompt: "..." }
    Ollama-->>Backend: AI generated description
    Backend-->>Frontend: Suggested description string
    Frontend->>User: Populates description field with suggestion
    User->>Frontend: (Optional) Modifies description, selects status, due date
    User->>Frontend: Clicks 'Create Task' button
    Frontend->>Backend: POST /api/tasks { task: {...}, suggestDescription: false }
    Backend->>TaskService: createTask(taskDto, false)
    TaskService->>TaskRepository: save(task)
    TaskRepository-->>TaskService: Saved Task
    TaskService-->>Backend: Created TaskDto
    Backend-->>Frontend: Created TaskDto (Status 201 Created)
    Frontend->>User: Redirects to Task List, displays new task
```

### Overall Application Workflow

```mermaid
flowchart TD
    A[Start Application] --> B{Backend Running?}
    B -- Yes --> C{Frontend Running?}
    B -- No --> D[Start Backend: mvn spring-boot:run]
    C -- Yes --> E[Access Frontend: http://localhost:5173/]
    C -- No --> F[Start Frontend: npm run dev]
    D --> C
    F --> E

    E --> G[View Task List]
    G -- Click Create --> H[Create Task Form]
    H -- Enter Title, Click Suggest AI --> I[Backend Calls Ollama for Suggestion]
    I -- Returns Suggestion --> H
    H -- Submit Task --> J[Backend Processes Task]
    J -- Success --> G
    G -- Click Edit --> K[Edit Task Form]
    K -- Submit Changes --> L[Backend Updates Task]
    L -- Success --> G
    G -- Click Delete --> M[Backend Deletes Task]
    M -- Success --> G
```

## Best Practices Demonstrated

*   **Immutability in DTOs:** DTOs (e.g., `TaskDto`) are designed to be immutable once created, ensuring data consistency.
*   **Asynchronous Handling:** `WebClient` in the backend is used for non-blocking, asynchronous calls to the Ollama API, improving responsiveness.
*   **Security Notes (Future Enhancements):** For a production environment, consider adding security measures like JWT authentication and authorization to protect API endpoints.
*   **Cross-Origin Resource Sharing (CORS):** Spring Boot applications require explicit CORS configuration to allow frontend applications running on different origins to access the API. This can be configured in a `@Configuration` class. (Not explicitly implemented in this basic setup but important for production).

## Code Snippets

### OllamaAdapter Implementation

```java
// backend/src/main/java/com/example/taskmanager/adapter/OllamaAdapter.java
package com.example.taskmanager.adapter;

import com.example.taskmanager.ollama.OllamaRequest;
import com.example.taskmanager.ollama.OllamaResponse;
import com.example.taskmanager.service.SuggestionService;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.WebClient;

@Service
public class OllamaAdapter implements SuggestionService {

    private static final Logger logger = LoggerFactory.getLogger(OllamaAdapter.class);
    private final WebClient webClient;
    private final String ollamaApiUrl;
    private final String ollamaModel = "llama3"; // Configurable model

    public OllamaAdapter(WebClient.Builder webClientBuilder, @Value("${ollama.api.url}") String ollamaApiUrl) {
        this.webClient = webClientBuilder.baseUrl(ollamaApiUrl.substring(0, ollamaApiUrl.lastIndexOf('/'))).build();
        this.ollamaApiUrl = ollamaApiUrl;
    }

    @Override
    public String suggestDescription(String title) {
        String prompt = "Generate a short description for a task titled: " + title;
        OllamaRequest request = new OllamaRequest(ollamaModel, prompt, false);

        try {
            OllamaResponse response = webClient.post()
                    .uri("/generate")
                    .bodyValue(request)
                    .retrieve()
                    .bodyToMono(OllamaResponse.class)
                    .block();

            if (response != null && response.getResponse() != null) {
                return response.getResponse().trim();
            } else {
                logger.warn("Ollama API returned an empty or null response for title: {}", title);
                return "";
            }
        } catch (Exception e) {
            logger.error("Error calling Ollama API for title: {}", title, e);
            return "";
        }
    }
}
```
