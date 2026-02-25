# CLAUDE.md — AI Assistant Guide for PYR

## Project Overview

**PYR** (Preguntas y Respuestas — Questions & Answers) is a Spring Boot application that implements a **RAG (Retrieval-Augmented Generation)** system in Spanish. It ingests PDF documents, indexes them in Elasticsearch with vector embeddings, performs hybrid keyword+semantic search, and generates context-aware answers via the OpenAI API.

---

## Technology Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Framework | Spring Boot | 3.1.5 |
| Web | Spring WebFlux (reactive) | — |
| Java | Java 17 | 17 |
| Build | Maven (wrapper) | 3.9.5 |
| AI | OpenAI API (GPT-3.5-Turbo-16k) | — |
| Search | Elasticsearch | 8.9.2 |
| PDF Parsing | Apache PDFBox | 2.0.19 |
| Token Counting | JTokkit | 0.6.1 |
| Code Gen | Lombok | — |

---

## Repository Structure

```
/home/user/ai/
├── .mvn/wrapper/                  # Maven wrapper binaries
├── src/
│   ├── main/
│   │   ├── java/com/example/pyr/
│   │   │   ├── PyrApplication.java           # Spring Boot entry point
│   │   │   ├── web/
│   │   │   │   ├── Controller.java           # All REST endpoints
│   │   │   │   ├── WebConfig.java            # CORS configuration
│   │   │   │   └── Question.java             # Request DTO
│   │   │   ├── service/
│   │   │   │   ├── openai/
│   │   │   │   │   ├── OpenAiService.java    # OpenAI API client
│   │   │   │   │   └── model/                # OpenAI request/response DTOs
│   │   │   │   └── elastic/
│   │   │   │       ├── ElasticSearchService.java  # Elasticsearch client
│   │   │   │       ├── Config.java           # Elasticsearch connection setup
│   │   │   │       └── model/                # Domain models, search DTOs
│   │   │   └── utils/
│   │   │       ├── PdfReader.java            # PDF text extraction
│   │   │       └── Tokenizer.java            # OpenAI token counting
│   │   └── resources/
│   │       ├── application.properties        # App config (credentials)
│   │       └── docs/                         # PDF document storage
│   └── test/
│       └── java/com/example/pyr/
│           └── PyrApplicationTests.java      # Basic context load test
├── pom.xml                        # Maven dependency declaration
└── README.md                      # Spanish setup instructions
```

---

## Package Conventions

Base package: `com.example.pyr`

| Sub-package | Purpose |
|-------------|---------|
| `web` | REST controllers, CORS config, request DTOs |
| `service.openai` | OpenAI API calls + request/response models |
| `service.elastic` | Elasticsearch operations + domain models |
| `utils` | Stateless utility classes (PDF, tokenization) |

---

## REST API Endpoints

All endpoints are defined in `Controller.java`:

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/ask` | Single-turn Q&A (hybrid search + OpenAI completion) |
| `POST` | `/ask/stream` | Streaming Q&A response (word-by-word via SSE/Flux) |
| `POST` | `/conversations/start` | Start conversational thread (tracks state via cookies) |
| `DELETE` | `/cancel/thread/{threadId}` | Cancel an active conversation thread |
| `POST` | `/documents/upload` | Parse PDF and bulk-index into Elasticsearch |
| `DELETE` | `/documents/{id}` | Remove a document from the Elasticsearch index |

**Request body for `/ask` and `/ask/stream`:**
```json
{ "question": "¿Qué es el régimen jurídico?" }
```

---

## Build & Run

### Prerequisites
- JDK 17+
- Maven 3.6.3+ (or use the included `mvnw` wrapper)
- Active Elasticsearch 8.9+ cluster
- Valid OpenAI API key

### Commands

```bash
# Build (compile + test)
./mvnw clean install

# Run the application
./mvnw spring-boot:run

# Run tests only
./mvnw test
```

The application starts on the default Spring Boot port **8080**.

---

## Configuration

Credentials live in `src/main/resources/application.properties`:

```properties
openai.api.key     = <OPENAI_API_KEY>
elasticsearch.url  = <ELASTICSEARCH_CLUSTER_URL>
elasticsearch.username = <USERNAME>
elasticsearch.password = <PASSWORD>
```

> **IMPORTANT**: These credentials are currently committed in plaintext. Before any production deployment, move them to environment variables or a secrets manager and add `application.properties` to `.gitignore`.

---

## Core Architecture

### RAG Flow (`/ask`)
1. User sends a natural-language question.
2. `OpenAiService.embedding()` generates a vector embedding of the question.
3. `ElasticSearchService.hybridSearch()` runs a hybrid query:
   - **BM25 keyword search** (boost 0.8)
   - **KNN vector search** (boost 0.2)
4. Top matching document chunks are assembled into a context prompt.
5. Token count is checked via `Tokenizer` (stays within GPT-3.5-Turbo-16k limit).
6. `OpenAiService.createQuestion()` calls OpenAI Chat Completions API.
7. Response is returned to the user.

### Streaming Flow (`/ask/stream`)
- Same as above, but `OpenAiService.createStreamQuestion()` returns a `Flux<String>` using WebClient in streaming mode.
- Content is pushed to the client word-by-word via Server-Sent Events.

### Document Ingestion (`/documents/upload`)
1. `PdfReader.readPdfPerPage()` extracts text per page from a PDF file.
2. Each page is embedded via `OpenAiService.embedding()`.
3. `ElasticSearchService.createBulk()` bulk-indexes all pages with their vectors.
4. The PDF path is currently hardcoded to `docs/regimen-juridico-del-sector-publico.pdf`.

---

## Code Conventions

- **Language**: Comments and variable names are in Spanish; class/method names are in English.
- **Lombok**: All model/DTO classes use `@Builder`, `@Data`, or `@NoArgsConstructor`/`@AllArgsConstructor` — do not write manual getters/setters.
- **Dependency Injection**: Use `@Autowired` field injection (existing pattern — prefer constructor injection for new code).
- **Reactive**: Use `Flux<T>` for streaming responses; use `RestTemplate` for blocking/synchronous OpenAI calls.
- **DTOs**: Place request/response objects in the corresponding `model/` sub-package.

---

## Testing

- Framework: **JUnit 5** via `spring-boot-starter-test`
- Location: `src/test/java/com/example/pyr/`
- Current coverage: One smoke test (`PyrApplicationTests`) that verifies the Spring context loads.
- Run tests: `./mvnw test`
- Test reports: `target/surefire-reports/`

When adding new features, at minimum add a `@SpringBootTest` integration test verifying the new endpoint/service loads. Service-level unit tests (mocking OpenAI and Elasticsearch clients) are preferred for business logic.

---

## Known Issues & TODOs

| Location | Issue |
|----------|-------|
| `application.properties` | **CRITICAL**: API keys committed in plaintext |
| `WebConfig.java` | CORS allows all origins (`/**`) — restrict in production |
| `Controller.java:100` | `TODO: Pendiente tratar la cookie` — cookie handling incomplete |
| `Tokenizer.java:59` | TODO about +3 token discrepancy for chat context |
| `Controller.java` | `cancelthread()` uses GET internally despite DELETE mapping |
| `HibridRequest.java` | Typo: "Hibrid" should be "Hybrid" |
| `ElasticSearchService.java` | PDF path is hardcoded — should be configurable |
| `OpenAiService.java` | Assistant ID (`asst_AcQ0XdPrTgMIk4amo3fSU1NR`) is hardcoded |
| All endpoints | No authentication or authorization layer |

---

## Git Workflow

- **Main branch**: `master`
- **Feature branches**: Use descriptive names prefixed with `claude/` for AI-assisted branches.
- Commit messages should be in English and describe the **what and why**.
- There is no CI/CD pipeline configured — all verification is manual.

---

## Security Checklist (Before Any Deployment)

- [ ] Move all credentials from `application.properties` to environment variables
- [ ] Add `application.properties` to `.gitignore` and rotate exposed keys
- [ ] Restrict CORS origins in `WebConfig.java`
- [ ] Add authentication/authorization (Spring Security recommended)
- [ ] Remove hardcoded file paths and assistant IDs into configuration
- [ ] Enable HTTPS
