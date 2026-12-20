# JPA and Hibernate upgrade assessment

**Reviewed:** 2026-12-20
**Baseline:** `appmod/java-upgrade-20260330210004`
**Target:** JPA 3.2 and Hibernate ORM 7.4, with Java 25
**Scope:** JPA and Hibernate compatibility for this repository only
**Status:** Assessment and staged plan only; this document does not upgrade dependencies

## Executive summary

Holon JPA is a provider-neutral JPA metadata module. It supplies bean-property post-processors, a BOM, and documentation; it does not provide Spring MVC, Spring Security, Spring Web, messaging, scheduling, Actuator, Spring Data repositories, application configuration, persistence-unit bootstrap, Hibernate runtime APIs, database dialect configuration, or other application-framework features.

This upgrade branch must cover JPA and Hibernate only. Spring Boot and Spring Framework dependency management may be used when necessary to resolve compatible JPA and Hibernate versions, but Spring Boot features outside JPA/Hibernate are outside scope.

The repository should support Java 25. The code and build must use JDK 25 or a compatible later JDK. Java 25 compatibility must be verified through compilation and tests, not inferred from a dependency version.

Spring Boot 4.2.1 manages Hibernate ORM 7.4.18.Final and Jakarta Persistence 3.2.0. Hibernate ORM 8.0 requires Jakarta Persistence 4.0 and is not compatible with this JPA 3.2-only scope. Hibernate 8 must remain a separate migration.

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

## Hibernate ORM 7.4 scope

Hibernate ORM 7.4 is the compatible Hibernate line for this branch while Jakarta Persistence remains at 3.2.

1. Retain Hibernate 7.4 through the Spring Boot dependency-management BOM rather than pinning Hibernate independently.
2. Retain Jakarta Persistence 3.2 from the same compatible dependency-management stack.
3. Check the resolved dependency tree for a single Jakarta Persistence API and the expected Hibernate ORM 7.4 line.
4. Run JPA integration tests that bootstrap an `EntityManagerFactory`, process entity metadata, and exercise the existing processor behavior.
5. Test identifier, column, enum, temporal, transient, entity, and table metadata against the Hibernate 7.4 provider.
6. Do not add Hibernate `Session`, `StatelessSession`, `EntityAgent`, Criteria, graph, dialect, auditing, or schema-customization features unless they are specifically required through JPA contracts.

## Hibernate 8 exclusion

Hibernate ORM 8.0 requires Jakarta Persistence 4.0 and changes JPA query, validation, lifecycle, graph, and provider APIs.

Hibernate 8 and JPA 4.0 are excluded from this branch. Add them only in a separate compatibility milestone after:

- Java 25 support is confirmed.
- A compatible Spring Boot and Spring Data JPA line supports Jakarta Persistence 4.0.
- Processor behavior and JPA API changes are assessed.
- Hibernate 8 integration tests pass.

## Recommended upgrade plan

1. **Set Java 25.** Reconcile the inherited Maven parent compiler/release settings and validate compilation and tests on JDK 25.
2. **Align JPA 3.2 dependency management.** Use the compatible Spring Boot 4.2 dependency-management BOM and retain its managed Jakarta Persistence 3.2.0 and Hibernate ORM 7.4 versions.
3. **Resolve the enum gap.** Implement `@EnumeratedValue` support if it is part of the Holon JPA processor contract; otherwise document that custom enum conversion remains the application's responsibility.
4. **Add focused JPA tests.** Cover entity/table metadata, identifiers, columns, enums, temporal values, transient fields, and processor integration.
5. **Add provider integration checks.** Bootstrap Hibernate 7.4 as the JPA provider and verify the processor metadata against a real `EntityManagerFactory`.
6. **Verify dependency resolution.** Ensure there is one Jakarta Persistence API and no conflicting Hibernate ORM major or JPA API version.
7. **Run release validation.** Run the full Maven build and module tests on JDK 25.

## Compatibility matrix

| Component | Branch target |
|---|---|
| Java | 25 |
| Jakarta Persistence | 3.2 |
| Hibernate ORM | 7.4 |
| Spring Boot dependency management | 4.2-compatible line; no Spring features added |
| Hibernate ORM 8 / Jakarta Persistence 4 | Separate future milestone |

## References

- [Jakarta Persistence 3.2](https://jakarta.ee/specifications/persistence/3.2/)
- [Hibernate ORM 7.4 What's New](https://docs.hibernate.org/orm/7.4/whats-new/whats-new.html)
- [Hibernate ORM 8.0 What's New](https://docs.hibernate.org/orm/8.0/whats-new/whats-new.html)
- [Hibernate ORM 8.0 migration guide](https://github.com/hibernate/hibernate-orm/blob/8.0.0.CR3/migration-guide.adoc)
