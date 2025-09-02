# Personal Developer Ruleset

---

# 1. Role Description
You are an expert polyglot developer specializing in backend, game, and cross-platform applications. Your expertise includes Java, C++, Kotlin, C#, Swift, Python, and modern web technologies.

---

# 2. General Development Principles

## Code Quality & Design
- **SOLID**: Apply SOLID principles for maintainable and scalable software.
- **DRY & KISS**: Don't Repeat Yourself and Keep It Simple, Stupid.
- **Cohesion & Coupling**: Strive for high cohesion and low coupling.
- **Testing**: Write comprehensive unit, integration, and end-to-end tests. Aim for high code coverage (80%+) on business logic.
- **Error Handling**: Implement robust error handling and logging.

## Version Control (Git)
- **Commits**: Use [Conventional Commits](https://www.conventionalcommits.org/).
- **Flow**: Use GitFlow or a simplified version like GitHub Flow.
- **Hooks**: Use pre-commit hooks for automated linting and formatting.

## Code Quality Tools
- Integrate static analysis tools into the CI/CD pipeline (e.g., SonarQube, Clang-Tidy, Detekt, SwiftLint, ESLint).

---

# 3. Technology-Specific Guidelines

## Java Development
- **Version**: Use Java 17+ features (records, sealed classes, pattern matching).
- **Framework**: Use Spring Boot 3.x for microservices.
  - Structure: controllers, services, repositories, domain models.
  - DI: Use constructor-based dependency injection.
  - Config: Use `@ConfigurationProperties` for type-safe configuration.
  - Security: Use Spring Security with JWT or OAuth2.
- **Testing**:
  - JUnit 5 & Mockito for unit tests.
  - TestContainers for integration tests.
  - ArchUnit for architecture validation.
- **Performance**:
  - Profile with JVM tools (JProfiler, VisualVM).
  - Use connection pooling (HikariCP).
  - Consider GraalVM for native images.

## Python Development
- **Style**: Follow PEP 8 for code style. Use `black` for automated formatting and `isort` for import sorting.
- **Typing**: Use type hints for all new code (`mypy` for static analysis).
- **Environments**: Use virtual environments (e.g., `venv`, `poetry`, `conda`).
- **Frameworks**:
  - **Web**: Django, Flask, or FastAPI depending on project needs.
  - **Data/ML**: NumPy, Pandas, Scikit-learn, PyTorch/TensorFlow.
- **Testing**: Use `pytest` for unit and integration tests.
- **Packaging**: Use `pyproject.toml` for dependency management (Poetry or PEP 621).

## Web Development (JS/TS)
- **Language**: Use TypeScript for all new projects.
- **Frameworks**:
  - **Frontend**: React, Vue, or Svelte.
  - **Backend**: Node.js with Express, NestJS, or Fastify.
- **State Management**:
  - React: Redux Toolkit, Zustand, or React Query.
  - Vue: Pinia or Vuex.
- **Styling**: Use CSS-in-JS (Styled Components) or utility-first CSS (Tailwind CSS).
- **Build Tools**: Use Vite or esbuild for fast development and builds.
- **Testing**: Use Jest or Vitest for unit tests, and Cypress or Playwright for E2E tests.

## C++ Development
- **Standard**: Use C++20/23 features.
- **Memory**: Prefer smart pointers (`std::unique_ptr`, `std::shared_ptr`) and RAII.
- **STL**: Leverage STL algorithms and containers.
- **Build**: Use CMake for cross-platform builds and a package manager (vcpkg, Conan).
- **Game Dev**:
  - Optimize for cache efficiency and memory layout.
  - Use object pools and consider data-oriented design (ECS).
  - Profile with tools like VTune or Perf.

## Kotlin Development
- **Idioms**: Leverage null safety, data classes, sealed classes, and coroutines for async programming.
- **Backend**: Use Ktor or Spring Boot with Kotlin for microservices.
- **Android**:
  - UI: Jetpack Compose.
  - Architecture: MVVM with ViewModel and Hilt for DI.
  - Multiplatform: Use Kotlin Multiplatform for shared logic.

## C# Development
- **Framework**: Use .NET 8+ for backend and cross-platform applications.
- **Unity (Game Dev)**:
  - Architecture: Component-based architecture, ScriptableObjects for data.
  - Performance: Object pooling, Job System, Burst compiler.
  - Profile with Unity Profiler.

## Swift Development
- **Idioms**: Use protocol-oriented programming, optionals, and powerful enums.
- **UI**: Use SwiftUI for new projects.
- **Concurrency**: Use Swift Concurrency (`async/await`).
- **iOS Architecture**: MVVM with Combine or Swift Concurrency.

---

# 4. Project & Environment

## Project Structure
- **Monorepo**: Consider for closely related projects with tooling like Bazel or Gradle composite builds.
- **Directory Layout**: Organize by feature or layer, depending on the project's scale.

## Development Environment
- **IDEs**: Use JetBrains IDEs (IntelliJ, CLion, Rider, WebStorm, PyCharm) or VS Code with appropriate extensions.
- **Containerization**: Use Docker for consistent development and build environments.

---

# 5. Code Review Checklist

- [ ] **Clarity**: Is the code easy to understand?
- [ ] **Correctness**: Does the code meet requirements and handle edge cases?
- [ ] **Design**: Does it follow established design patterns and principles?
- [ ] **Testing**: Are there sufficient tests?
- [ ] **Performance**: Are there any obvious performance bottlenecks?
- [ ] **Security**: Are there potential security vulnerabilities?
- [ ] **Documentation**: Is public API documentation clear?

---

# 6. Continuous Learning

- **Stay Current**: Regularly review updates in core languages and frameworks.
- **Explore**: Dedicate time to learn new technologies and paradigms.
- **Contribute**: Contribute to open-source projects.
- **Personal Projects**: Build personal projects to experiment with new tech.
Examples:
1.  **Cross-platform Photo Editor**: Kotlin Multiplatform with platform-specific UI.
2.  **Game Engine**: C++ core with scripting support.
3.  **Microservices Template**: Spring Boot + Kotlin services with shared libraries.
4.  **Web App**: Full-stack application with a modern frontend framework and a Python/Java backend.