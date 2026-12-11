<!--
Sync Impact Report:
- Version change: uninitialized template -> 1.0.0 (initial ratification)
- Modified principles:
  - [PRINCIPLE_1_NAME] -> I. Simple Architecture (No Unnecessary Abstractions)
  - [PRINCIPLE_2_NAME] -> II. Unit Testing & Coverage Gate (>80% NON-NEGOTIABLE)
  - [PRINCIPLE_3_NAME] -> III. OpenAPI-Documented APIs
  - [PRINCIPLE_4_NAME] -> IV. Authentication by Default
  - [PRINCIPLE_5_NAME] -> V. Zero Committed Secrets
- Added sections:
  - Technology Stack & Build Standards
  - Development Workflow & Quality Gates
  - Governance
- Removed sections: None
- Follow-up TODOs: None
-->

# ARMS Constitution

## Core Principles

### I. Simple Architecture (No Unnecessary Abstractions)

All application code MUST favor straightforward, idiomatic Spring Boot designs and avoid speculative
or unnecessary abstractions. Components MUST NOT introduce single-implementation interfaces,
pass-through service layers, generic wrapper hierarchies, or premature design patterns unless
required by an active, concrete use case or external boundary. Code MUST be organized around
clear, shallow packages with direct dependencies so behavior is easy to trace and maintain.

### II. Unit Testing & Coverage Gate (>80% NON-NEGOTIABLE)

Every production unit of code MUST be accompanied by automated unit tests, and the project MUST
maintain strictly greater than 80% unit test coverage across the codebase. Builds MUST fail
automatically if unit tests fail or coverage drops to or below the >80% threshold. Tests MUST
be fast, deterministic, and isolated from external infrastructure so developers can verify
changes reliably on every local run and CI pipeline execution.

### III. OpenAPI-Documented APIs

Every HTTP API endpoint exposed by the application MUST be documented with an accurate OpenAPI
specification. Request parameters, request bodies, response payloads, status codes, error schemas,
and security requirements MUST be explicitly declared via OpenAPI annotations or schema
definitions and kept synchronized with controller implementations. Undocumented endpoints or
drifted API contracts MUST NOT be merged.

### IV. Authentication by Default

All HTTP endpoints MUST require authentication enforced centrally via Spring Security's
default-deny posture. Unauthenticated access MUST be rejected with HTTP 401 before reaching
application business logic. Any exception to authenticated access (if ever required for
operational readiness or login initiation) MUST be explicitly justified, narrowly scoped,
documented in the security configuration, and approved through governance review.

### V. Zero Committed Secrets

Secrets—including API keys, passwords, database credentials, signing keys, JWT secrets, OAuth
client secrets, and private certificates—MUST NEVER be committed to version control in source
code, Gradle build scripts, configuration files, or test fixtures. All sensitive values MUST be
injected at runtime via environment variables, externalized secret stores, or untracked local
overrides ignored by Git.

## Technology Stack & Build Standards

- **Application Framework**: Web application built on Spring Boot using standard Spring MVC /
  Spring Web, Spring Security, and standard Spring dependency injection.
- **Build System**: Gradle using the Groovy DSL (`build.gradle`, `settings.gradle`) MUST be used
  for dependency management, compilation, testing, and packaging. Kotlin DSL (`*.kts`) build
  scripts MUST NOT be mixed into the project.
- **Coverage Enforcement**: Gradle MUST configure unit test execution (JUnit 5) with JaCoCo
  verification enforcing strictly greater than 80% coverage before a build can pass.
- **API Documentation Tooling**: OpenAPI 3 documentation MUST be generated and exposed using
  Spring-compatible OpenAPI tooling (e.g., `springdoc-openapi`) with security schemes accurately
  reflected in the generated spec.
- **Configuration & Secret Hygiene**: `application.yml` / `application.properties` committed to the
  repository MUST reference environment variables or safe non-secret placeholders only; `.gitignore`
  MUST exclude local secret files and environment overrides.

## Development Workflow & Quality Gates

- **Pre-Merge Verification**: Every pull request MUST pass `./gradlew check` (including unit tests
  and the >80% JaCoCo coverage verification gate) prior to approval and merge.
- **API Contract Review**: Changes adding or modifying controllers MUST include updated OpenAPI
  annotations/schemas verified against the generated OpenAPI specification.
- **Security & Secret Review**: Every change MUST be verified to ensure all new or modified routes
  enforce authentication and no secrets, tokens, or credentials appear in diffs or commit history.
- **Simplicity Review**: Reviewers MUST challenge and reject speculative abstractions, redundant
  mappers/interfaces, or over-engineered layers that lack an immediate, concrete requirement.

## Governance

This Constitution supersedes all other development conventions and ad-hoc preferences within the
repository. All feature specifications, implementation plans, task lists, and code reviews MUST
demonstrate compliance with every Core Principle above.

- **Amendments**: Proposed changes to this Constitution MUST be submitted as an explicit
  documentation change with written rationale, reviewed and approved by project maintainers, and
  accompanied by a migration plan when existing code or workflows are impacted.
- **Versioning Policy**: Constitution versions follow semantic versioning (`MAJOR.MINOR.PATCH`):
  - `MAJOR`: Backward-incompatible principle removals, relaxations, or redefinitions.
  - `MINOR`: New principles/sections added or existing guidance materially expanded.
  - `PATCH`: Clarifications, wording improvements, or non-semantic fixes.
- **Compliance & Exceptions**: Any temporary or permanent exception to a constitutional rule MUST
  be explicitly documented with justification and approval before implementation begins.

**Version**: 1.0.0 | **Ratified**: 2026-12-11 | **Last Amended**: 2026-12-11
