# AGENTS.md

## Project snapshot
- Spring Boot 4.0.6 app built with Maven Wrapper (`mvnw` / `mvnw.cmd`).
- Main package: `org.example.indst`.
- Current shape is minimal: one boot app, one REST controller, one JPA entity, one context-load test.

## Architecture map
- `src/main/java/org/example/indst/IndsTApplication.java` is the startup entrypoint (`@SpringBootApplication`).
- `src/main/java/org/example/indst/HelloController.java` exposes the only HTTP endpoint: `GET /` returns the plain string `"Hello Wrold!"`.
- `src/main/java/org/example/indst/entity/Student.java` is a JPA entity mapped to `students` with `id`, `firstName`, `lastName`, and unique `email`.
- There are no repository/service layers yet, so new persistence features should introduce those packages explicitly instead of growing the controller.

## Runtime and integration
- The app is wired to PostgreSQL in `src/main/resources/application.properties`.
- Local DB settings currently expect `jdbc:postgresql://localhost:5432/intern_demo` with user `toufik` and password `1234`.
- Hibernate DDL mode is `update`, so schema changes are applied on startup during development.
- `spring.jpa.show-sql=true` means SQL will appear in the console; use that when debugging entity mappings.

## Dependencies and conventions
- Lombok is used on entities (`@Getter`, `@Setter`, `@NoArgsConstructor` in `Student`) and is configured in the Maven compiler plugin.
- Web access is servlet-based (`spring-boot-starter-webmvc`), not reactive.
- Thymeleaf is on the classpath, but there are no templates yet under `src/main/resources/templates`.
- Keep package names under `org.example.indst` to match component scanning and test bootstrap.

## Developer workflow
- Run the app locally with `./mvnw spring-boot:run` (or `mvnw.cmd spring-boot:run` on Windows).
- Run tests with `./mvnw test`; the only current test is `IndsTApplicationTests.contextLoads()`.
- If a change touches entities or controllers, prefer adding focused tests rather than expanding the smoke test.
- `target/` is generated output; do not edit files there.

## Project-specific watchouts
- The root endpoint text is misspelled as `"Hello Wrold!"`; preserve it only if you are intentionally keeping compatibility.
- Because `ddl-auto=update` is enabled, changes to `Student` can alter the DB schema automatically.
- `HELP.md` contains the upstream Spring Boot reference links and notes about empty parent-POM overrides; use it as the project’s only existing documentation.

