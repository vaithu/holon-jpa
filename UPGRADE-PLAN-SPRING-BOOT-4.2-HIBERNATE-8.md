# JPA and Hibernate upgrade assessment

**Reviewed:** 2026-12-20
**Baseline:** `appmod/java-upgrade-20260330210004`
**Target:** Spring Boot 4.2 JPA dependency compatibility and Hibernate ORM 8 assessment, with Java 25
**Scope:** JPA and Hibernate compatibility for this repository only
**Status:** Assessment and staged plan only; this document does not upgrade dependencies

## Executive summary

Holon JPA is a provider-neutral JPA metadata module. It supplies bean-property post-processors, a BOM, and documentation; it does not provide Spring MVC, Spring Security, Spring Web, messaging, scheduling, Actuator, Spring Data repositories, application configuration, persistence-unit bootstrap, Hibernate runtime APIs, database dialect configuration, or other application-framework features.

This upgrade branch must cover JPA and Hibernate only. Spring Boot and Spring Framework dependency management may be used when necessary to resolve compatible JPA and Hibernate versions, but Spring Boot features outside JPA/Hibernate are outside scope.

The repository should support Java 25. The code and build must use JDK 25 or a compatible later JDK. Java 25 compatibility must be verified through compilation and tests, not inferred from a dependency version.

Spring Boot 4.2.1 manages Hibernate ORM 7.4.18.Final and Jakarta Persistence 3.2.0. Its 4.2 release notes do not describe a new JPA-specific feature; the relevant change for this branch is validating the Spring Data JPA 2026.1 and managed provider/API stack. Hibernate ORM 8.0.0.CR3, the latest 8.0 release candidate on the review date, requires Jakarta Persistence 4.0 and is not managed by Boot 4.2.1. Treat Hibernate 8 as a separate compatibility assessment, not as a supported Boot 4.2 provider combination.

## Current Holon JPA coverage

The source implements processors for JPA `@Column`, `@Enumerated`, `@Id`, `@Temporal`, `@Transient`, and entity/table metadata, plus the `holon-jpa-bom`.

There is no direct Hibernate dependency or provider-specific integration. The existing Jakarta Persistence API and Hibernate compatibility should be assessed through the JPA contracts and the processor behavior rather than by adding Hibernate runtime features.

The existing `@Enumerated` processor maps enum values by name or ordinal. Jakarta Persistence 3.2 also defines `@EnumeratedValue`, so enum support is the main JPA API gap to verify.

## Java compatibility

1. Use JDK 25 to compile, test, and package this branch.
2. Confirm the inherited Maven parent applies Java 25 as the source, target, and bytecode level.
3. Keep Java 25 in the README and compatibility matrix.
4. Use the module's existing Maven and test infrastructure; do not add framework-specific tooling.
5. Run the complete module test suite on JDK 25.

## JPA 3.2 scope

| Area | Required coverage |
|---|---|
| Entity and table metadata | Verify processors preserve entity, table, and schema metadata behavior with JPA 3.2 |
| Identifier metadata | Verify `@Id`, generated identifiers, and identifier annotation processor behavior |
| Column metadata | Verify `@Column` name, nullability, length, precision, scale, and insertion/update metadata |
| Enumerated values | Verify name/ordinal behavior and assess `@EnumeratedValue` support |
| Temporal metadata | Verify existing temporal mapping behavior |
| Transient metadata | Verify `@Transient` is excluded consistently |
| Processor integration | Run processor tests against the JPA 3.2 API |

The implementation must remain provider-neutral. JPA 3.2 annotations and contracts are the boundary; Hibernate-specific mappings and APIs are not added here.

## Spring Boot 4.2 and Spring Data JPA coverage

Spring Boot 4.2 updates its Spring Data baseline to 2026.1.0. Boot 4.2.1's dependency management selects Hibernate ORM 7.4.18.Final and Jakarta Persistence 3.2.0; it does not select Hibernate ORM 8 or Jakarta Persistence 4.0.

For this module the coverage is dependency and consumer compatibility, not new Spring functionality:

1. Keep Boot's BOM as dependency management; do not add Boot auto-configuration or Spring Data repository features to this library.
2. Verify the Spring Data JPA 2026.1 / Jakarta Persistence 3.2 dependencies resolve coherently for consuming applications.
3. Use a consumer-level smoke test, where available, to confirm a Boot 4.2 application can bootstrap its JPA `EntityManagerFactory` and use this module's metadata processors.
4. Confirm the effective provider is the BOM-managed Hibernate ORM 7.4 line and that only one Jakarta Persistence API version is present.

## Hibernate ORM 8 coverage and compatibility boundary

Hibernate ORM 8.0 is a pre-GA release candidate on the review date. Its migration guide identifies Jakarta Persistence 4.0 as a requirement. The JPA 4.0 and Hibernate 8 changes relevant to compatibility assessment include:

| Change area | What changes | Relevance to Holon JPA |
|---|---|---|
| Jakarta Persistence baseline | JPA 4.0 replaces JPA 3.2 and changes public contracts | Compile processors against the new API and identify annotation/type compatibility changes before claiming support |
| Validation lifecycle | Validation moves to distinct EntityManager and database lifecycle events; default groups now apply to `pre-insert`, `pre-update`, and `pre-upsert` | No current validation integration; document only if consumers rely on provider validation behavior |
| Query and statement API | Query operations are separated into selections and mutations; named mutation queries use `@NamedStatement` / `@NamedNativeStatement` | No query API in this module; no implementation work unless a future JPA-facing API is added |
| Stateless processing | JPA adds `EntityAgent`; Hibernate `StatelessSession` implements it and changes `insert()` / `fetch()` signatures | No session or persistence-runtime API here; validate only if a future module exposes these contracts |
| Timeout APIs | JPA exposes its `Timeout` type and Hibernate aligns timeout API signatures | No direct impact on current bean processors |
| Mapping and bootstrap | Package/module descriptors and scanner inventories have explicit registration and validation rules | Relevant only if the library later adds provider bootstrap or mapping scanning; neither is current scope |
| Hibernate API removals/revisions | Deprecated `org.hibernate.transform` and `Session.replicate()` are removed; procedure, filter, and other provider APIs change | No direct impact: the module currently has no Hibernate-specific API dependency |

Hibernate 8 and JPA 4.0 are therefore included in the upgrade assessment but are not part of the Boot 4.2-supported target. Revisit implementation support after Hibernate 8 reaches a final release and a compatible Boot/Spring Data JPA dependency-management line is available. Until then, keep production compatibility on the Boot 4.2-managed JPA 3.2 / Hibernate 7.4 stack.

## Recommended upgrade plan

1. **Set Java 25.** Reconcile the inherited Maven parent compiler/release settings and validate compilation and tests on JDK 25.
2. **Align the Boot 4.2 JPA stack.** Use the Spring Boot 4.2 dependency-management BOM and retain its managed Spring Data 2026.1, Jakarta Persistence 3.2.0, and Hibernate ORM 7.4 versions.
3. **Resolve the enum gap.** Implement `@EnumeratedValue` support if it is part of the Holon JPA processor contract; otherwise document that custom enum conversion remains the application's responsibility.
4. **Add focused JPA tests.** Cover entity/table metadata, identifiers, columns, enums, temporal values, transient fields, and processor integration.
5. **Validate Boot 4.2 consumption.** Where a consumer sample is available, bootstrap JPA through Boot 4.2 and verify the module's processors with the BOM-managed Hibernate 7.4 provider.
6. **Assess Hibernate 8 separately.** Track JPA 4.0 API changes and the Hibernate 8 migration guide; do not override the Boot 4.2 BOM to force Hibernate 8 into the JPA 3.2 stack.
7. **Verify dependencies and release.** Ensure the resolved JPA/provider versions are coherent, then run the full Maven build and module tests on JDK 25.

## Compatibility matrix

| Component | Branch target |
|---|---|
| Java | 25 |
| Jakarta Persistence | 3.2 |
| Hibernate ORM | 7.4 |
| Spring Boot / Spring Data JPA | Boot 4.2 / Spring Data 2026.1 dependency compatibility only |
| Hibernate ORM 8 / Jakarta Persistence 4 | Assessed, not supported by the Boot 4.2-managed stack; revisit after GA and compatible dependency management |

## References

- [Jakarta Persistence 3.2](https://jakarta.ee/specifications/persistence/3.2/)
- [Jakarta Persistence 4.0](https://jakarta.ee/specifications/persistence/4.0/)
- [Spring Boot 4.2 release notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes)
- [Spring Boot 4.2.1 dependency management](https://github.com/spring-projects/spring-boot/blob/v4.2.1/platform/spring-boot-dependencies/build.gradle)
- [Hibernate ORM 7.4 What's New](https://docs.hibernate.org/orm/7.4/whats-new/whats-new.html)
- [Hibernate ORM 8.0 migration guide](https://github.com/hibernate/hibernate-orm/blob/8.0/migration-guide.adoc)
- [Hibernate ORM 8.0 release candidates](https://github.com/hibernate/hibernate-orm/releases)
