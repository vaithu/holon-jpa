# Spring Boot 4.2 and Hibernate 8 upgrade assessment

**Reviewed:** 2026-12-20
**Baseline:** `appmod/java-upgrade-20260330210004` at `9a34ada`
**Scope:** Spring Boot 4.1/4.2 and Hibernate ORM 7.x/8.x feature coverage in this repository.
**Status:** Assessment and staged plan only; this document does not upgrade dependencies.

## Executive summary

Holon JPA in this repository is a small, provider-neutral JPA metadata module: it supplies bean-property post-processors, a BOM, and documentation. The requested base already imports Spring Boot 4.1.1 dependency management and receives Jakarta Persistence 3.2.0 from that BOM. It does not provide Spring Boot auto-configuration, persistence-unit setup, Hibernate query APIs, database dialects, or ORM runtime features. Consequently, almost all Spring Boot and Hibernate release features below are outside its existing scope.

There is a material version mismatch in the requested target. Spring Boot 4.2.1 manages Hibernate ORM **7.4.18.Final** and Jakarta Persistence **3.2.0**. Hibernate ORM 8.0 is still a release candidate (8.0.0.CR3 on the review date) and requires Jakarta Persistence **4.0**. Do not force Hibernate 8 into the Boot 4.2.1 managed stack without a compatible Spring Data/JPA integration matrix. The safe first step is Boot 4.2.1 with the managed Hibernate 7.4/JPA 3.2 line; evaluate Hibernate 8 separately after its final release and ecosystem compatibility are established.

## Current Holon JPA coverage

The current source implements processors for JPA `@Column`, `@Enumerated`, `@Id`, `@Temporal`, `@Transient`, and entity/table metadata, plus the `holon-jpa-bom`. Its parent POM imports the Spring Boot 4.1.1 BOM, which manages Hibernate 7.4.5.Final and Jakarta Persistence 3.2.0. There is no direct Hibernate dependency or Boot auto-configuration module. The README still claims a Java 8 baseline; reconcile that documentation with the compiler level in the inherited parent before declaring a supported baseline. (Maven was unavailable in the assessment environment, so the effective compiler target was not verified.)

The existing `@Enumerated` processor maps enum values by name or ordinal. It does not recognize the Jakarta Persistence 3.2 `@EnumeratedValue` feature, so a custom enum database value is a concrete coverage gap to assess during the JPA 3.2 step.

## Spring Boot 4.1 and 4.2

The entries below cover the new-and-noteworthy feature areas and JPA-relevant upgrade changes from each release line, rather than every patch-level fix or third-party dependency update. Coverage means coverage by **this Holon JPA repository**, not by Spring Boot itself.

| Release | New feature area | Holon JPA coverage |
|---|---|---|
| 4.1 | Spring gRPC server/client support; Jackson read/write/factory configuration; configuration-import encodings | Not covered; unrelated application/runtime infrastructure |
| 4.1 | HTTP client cookie controls and outbound-address filtering (SSRF mitigation) | Not covered; HTTP client behavior |
| 4.1 | Async context propagation; observation conventions; OpenTelemetry SDK, OTLP, limits, samplers, SSL, and environment-variable configuration | Not covered; observability infrastructure |
| 4.1 | RabbitMQ Streams SSL and service connections; Log4j rotation; embedded LDAP SSL; simple JMS listener-container configuration | Not covered; messaging/logging/LDAP infrastructure |
| 4.1 | Docker Compose failure logs; OAuth2 JWT authority expressions; Spring Batch MongoDB support; Redis listener auto-configuration | Not covered; application integrations |
| 4.1 | Lazy JDBC physical-connection acquisition; process fields in the Actuator info endpoint | Not covered; datasource/runtime management |
| 4.1 | Gradle/Maven build-image, build-info, and layer configuration; restored Spock support | Not covered; build and test tooling |
| 4.1 | Miscellaneous: empty YAML values/default binding, OTLP builder customizers, Spring Data REST delete response configuration | Not covered; outside this module |
| 4.1 | `EntityManagerFactoryBuilder` can now add `PersistenceUnitPostProcessor` instances | **Not covered.** This is a Boot integration hook; Holon JPA does not configure the factory or provide a Boot adapter. |
| 4.1 upgrade | Refined Spring Data JPA repository bootstrap-mode behavior; removal of Boot 4.0 deprecations and other runtime/build changes | Not covered; validate in consuming applications |
| 4.2 | Generic AMQP 1.0 and RabbitMQ AMQP 1.0 support; default-value property placeholders; fail-on-warning/error mode for the properties migrator | Not covered; application configuration/messaging |
| 4.2 | Faster executable-jar startup, auto-configuration sorting, and DevTools restart | Not covered; framework startup |
| 4.2 | LDAP SSL/LDAPS and embedded-server authentication controls | Not covered; LDAP integration |
| 4.2 | OpenTelemetry semantic conventions, shared OTLP endpoint/header/compression settings, configurable tracing MDC keys, baggage tags | Not covered; observability |
| 4.2 | Custom message-source configuration; dedicated Kafka admin instances; configurable GraphQL HTTP/SSE methods | Not covered; application integrations |
| 4.2 | Image-based buildpack cache; run-image OS compatibility checks; Maven plugin test classpath selection | Not covered; build tooling |
| 4.2 upgrade | Deprecation of Boot `RestTemplate` support, Apache Pulsar starter support, and AMQP 0.9 artifact/package moves; forwarded-header and server-property changes | Not covered; consuming-application migration required |

The repository already uses Boot 4.1.1 dependency management, including its Spring Data JPA bootstrap behavior, Hibernate 7.4.5.Final, and Jakarta Persistence 3.2.0. Boot 4.2 moves to Spring Framework 7.1 and Spring Data 2026.1. The Boot 4.2.1 dependency-management source lists Hibernate 7.4.18.Final and Jakarta Persistence 3.2.0; it does not manage Hibernate 8.

## Hibernate ORM 7.x and 8.x

The Hibernate 7.x line includes releases through 7.4.18 on the review date. Hibernate 8.0.0.CR3 is pre-GA, so its feature and migration surface may still change. The following groups focus on capabilities and migration changes relevant to a JPA library; consult the release-series guides for the full list of additions and dialect-specific details.

| Line | New capability or significant change | Holon JPA coverage |
|---|---|---|
| 7.x | Jakarta Persistence 3.2 support; Java 17 minimum; Hibernate Models replaces Hibernate Commons Annotations for model introspection | The imported Boot BOM already provides JPA 3.2. The processors use JPA annotations but do not use Hibernate's internal model metadata. No Hibernate-specific integration exists. |
| 7.x | Closer alignment with JPA contracts, including changes to Hibernate-specific Session, graph, annotation, and type APIs | Not covered; runtime API migration belongs to Hibernate consumers. |
| 7.x | ORM query, mapping/type, domain-model validation, `StatelessSession`, and schema/DDL behavior improvements and changes | Not covered by this metadata-only module; validate mappings, generated SQL, and runtime behavior in applications. |
| 7.x | Jakarta Persistence 3.2 enum value support (`@EnumeratedValue`) | **Partial gap:** existing conversion handles only `@Enumerated` name/ordinal semantics. Add processor support only if Holon promises enum-value-aware conversion; otherwise document that conversion remains the application's responsibility. |
| 8.x | Jakarta Persistence 4.0 requirement, including a reworked query/statement API and validation lifecycle groups | Not covered; the current Boot 4.1.1 baseline and target Boot 4.2.1 BOM both manage JPA 3.2. This is a compatibility blocker for the requested combined target. |
| 8.x | Jakarta Data/Hibernate Processor repository discovery and instantiation support | Not covered; this repository's bean processors are not the Hibernate annotation processor or a repository implementation. |
| 8.x | `EntityAgent`/`StatelessSession`, query/transaction timeout, Criteria/entity-graph, filter, and SQL-restriction changes | Not covered; ORM runtime behavior and API surface. |
| 8.x | Graph-based flushing, SQL AST/translator and JDBC handling changes; stricter mapping, locking, validation, and bootstrap behavior | Not covered; requires provider-level integration and regression testing, not changes to these metadata processors alone. |
| 8.x | Core history/auditing and temporal-table capabilities documented in the migration guide | Not covered; this project has no auditing, history, or persistence runtime module. |

## Recommended upgrade plan

1. **Upgrade the existing Boot baseline.** Move the imported BOM from Spring Boot 4.1.1 to 4.2.1 and retain its managed Hibernate 7.4.18.Final and Jakarta Persistence 3.2.0. Keep Hibernate 8.0.0.CR3 out of the managed dependency graph.
2. **Confirm the library's supported Java baseline.** Boot 4 and Hibernate 7 require Java 17 or newer. Check the inherited compiler target and supported runtime, reconcile the README's Java 8 claim, and keep bytecode compatibility separate from the JDK needed to build/test if appropriate.
3. **Verify the JPA 3.2 surface already in use.** The current BOM already manages JPA 3.2. Review annotation/type changes and add focused tests for the existing processors and for `@EnumeratedValue`; implement custom enum-value conversion only if it is part of Holon JPA's intended contract.
4. **Validate the Boot 4.2 consuming stack.** Use Boot's dependency management without overriding Hibernate; check the resolved dependency tree for a single Jakarta Persistence API and Hibernate ORM 7.4. Run module tests and an integration sample that boots an `EntityManagerFactory`, processes entity metadata, and exercises enum, identifier, temporal, transient, and column metadata.
5. **Treat Hibernate 8 as a separate compatibility milestone.** Wait for a final Hibernate 8 release, then check its published Java/JPA requirements and confirm Spring Boot and Spring Data support Jakarta Persistence 4.0. If the stack requires a later Boot/Spring Data line, move all components together rather than overriding Hibernate alone.
6. **When the compatibility gate is met, run a dedicated JPA 4.0 migration.** Update the API and tests, account for validation lifecycle changes (`pre-insert`/`pre-update`/`pre-upsert` versus entity lifecycle events), recompile downstream integrations, and test schema generation, locking, queries, and enum conversion. Add provider-specific support only behind optional integration modules; keep the core processors provider-neutral.
7. **Release only with an explicit compatibility matrix.** Document supported Java, Jakarta Persistence, Hibernate, and Spring Boot versions; run the full Maven build and downstream integration tests on the declared JDK; publish migration notes for any changed enum conversion or API baseline.

## References

- [Spring Boot 4.1 release notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.1-Release-Notes)
- [Spring Boot 4.2 release notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes)
- [Spring Boot 4.2.1 dependency management](https://github.com/spring-projects/spring-boot/blob/v4.2.1/platform/spring-boot-dependencies/build.gradle)
- [Hibernate ORM 7.0 migration guide](https://github.com/hibernate/hibernate-orm/blob/7.0.0/migration-guide.adoc)
- [Hibernate ORM 7.4 What's New](https://docs.hibernate.org/orm/7.4/whats-new/whats-new.html)
- [Hibernate ORM 8.0.0.CR3 migration guide](https://github.com/hibernate/hibernate-orm/blob/8.0.0.CR3/migration-guide.adoc)
- [Hibernate ORM 8.0 What's New](https://docs.hibernate.org/orm/8.0/whats-new/whats-new.html)
- [Hibernate ORM 8.0.0.CR3 release](https://github.com/hibernate/hibernate-orm/releases/tag/8.0.0.CR3)
- [Jakarta Persistence 3.2](https://jakarta.ee/specifications/persistence/3.2/)
