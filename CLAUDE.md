# Bookstore (Bookshop practice project)

Spring Boot + Kotlin practice project that grows through six milestones (M1 to M6). The full plan and per-milestone checklists live in the Obsidian note `/mnt/c/Think-tank/Spring Boot/Bookshop Practice Project.md`. Read it at the start of a session, and keep the progress log below up to date.

## Stack

- Kotlin 2.4, Spring Boot 4.2, Java 21 (toolchain)
- Gradle with the **Groovy DSL** (`build.gradle`). This is deliberate, so don't convert it to Kotlin DSL.
- Config in `src/main/resources/application.yml` (not `.properties`)
- Package root: `com.example.bookstore`

## Commands

Run from the project root. In a plain WSL shell, `JAVA_HOME` may need to point at SDKMAN's JDK 21:

```bash
export JAVA_HOME=~/.sdkman/candidates/java/21.0.13.1+2-tem
./gradlew bootRun      # run the app
./gradlew test         # run tests
./gradlew build        # compile, test, package
```

Health check once running: `curl localhost:8080/actuator/health`

## Conventions

- **Never modify anything unless the user specifically requests that change.** This includes code, build files, notes, this file and the progress log. Explain, suggest and ask first. Answering a question or reporting a result is not a request to edit.
- Version control is handled by the user. Do not commit, branch or tag unless asked.
- The user is learning: explain what and why as you go, rather than only generating code.
- Spring Boot 4 renamed and split some starters (e.g. `spring-boot-starter-webmvc`) and uses Jackson 3 (`tools.jackson.*`). Check coordinates before assuming older names.
- Write a short ADR in `docs/adr/` for each major decision.
- Test layers: unit (no Spring), slice (`@WebMvcTest`, `@DataJpaTest`), integration (`@SpringBootTest` + Testcontainers).

## Progress Log

Update this at the end of each session: what was done, what is in flight, what is next.

- **Started:** 2026-12-16
- **Current milestone:** M1 Foundations
- **Done so far:**
  - Project generated from Initializr
  - Added dependencies: `spring-boot-starter-webmvc`, `spring-boot-starter-actuator`, `tools.jackson.module:jackson-module-kotlin` (resolve and compile OK)
  - Converted `application.properties` to `application.yml`
  - Added this file
- **M1 still open:**
  - [x] Run the app and hit `/actuator/health` (status UP, groups: liveness, readiness)
  - [x] Logging: per-profile config (`dev` readable, `prod` JSON)
  - [ ] Custom `HealthIndicator`; choose exposed Actuator endpoints
  - [ ] Kotlin plugin experiment: break `kotlin-spring` on purpose and note what fails
  - [ ] Null-safety check in controllers and config
  - [ ] Tag `m1`
- **Notes:**
