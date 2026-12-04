# sequeless-build

Build conventions for the Sequeless repos. It publishes a Maven parent POM with no Spring dependency and a BOM for host applications. It also provides reusable GitHub workflows and a Renovate preset.

## Use it

Library repos inherit the parent POM. Host applications import the BOM. Both artifacts are on GitHub Packages, so consumers need a token, even for public packages.

Add the GitHub Packages repository to your root POM:

```xml
<repositories>
  <repository>
    <id>github</id>
    <url>https://maven.pkg.github.com/sequeless/*</url>
  </repository>
</repositories>
```

Use server ID `github` in `~/.m2/settings.xml`. See Build and test for the token setup.

Inherit the parent POM with this snippet. Replace the `<version>` placeholder with the parent version in [Status](#status).

```xml
<parent>
  <groupId>org.sequeless</groupId>
  <artifactId>sequeless-build-parent</artifactId>
  <version>VERSION</version>
</parent>
```

## Modules

| Module | Purpose |
|---|---|
| [`sequeless-build-parent`](sequeless-build-parent/) | Parent POM for Sequeless modules. No Spring: consumers import Spring Boot's BOM themselves when they need it. Published as `org.sequeless:sequeless-build-parent`. |
| [`sequeless-bom`](sequeless-bom/) | BOM for host applications. Lists released versions only. Libraries do not import it. Published as `org.sequeless:sequeless-bom`. |
| [`bom-contracts`](bom-contracts/) | Test-only module. Runs every testkit contract against the BOM's versions before a BOM release. Never deployed. |

The root POM aggregates these modules. It is never deployed.

## Public contracts

### Parent POM

`sequeless-build-parent/pom.xml` defines the parent.

- The build enforces Java 25 as the build JDK (sequeless-build-parent/pom.xml:208-210).
- Library releases target Java 21 (:37).
- The enforcer bans Spring, Jena and Lombok only when `sequeless.enforcer.core.skip` is `false` (:226-235).
- Dependency analysis fails the build on warnings (:242-259).
- Spotless check runs at verify (:274-286).
- JaCoCo prepares agents and writes reports (:288-312).
- The release profile adds source and Javadoc jars (:318-350).

The parent manages only ArchUnit versions (:47, :67-89). It declares plugin versions as properties (:50-61).

### BOM

The BOM in `sequeless-bom/pom.xml` has no parent and lists released versions only in `dependencyManagement` (:30-217).

`bom-contracts/pom.xml` runs contract tests against BOM-resolved artifacts.

The BOM pins released versions. Renovate updates the pins, and release-please releases each new BOM version.

### Reusable workflows

| Workflow | Inputs | Secrets |
|---|---|---|
| `maven-ci.yml` | java-version (default 25), maven-args (default verify) | PACKAGES_READ_TOKEN (optional) |
| `maven-codeql.yml` | languages (default ["java-kotlin"]), java-version | PACKAGES_READ_TOKEN (optional) |
| `maven-sonar.yml` | java-version, sonar-organization (default sequeless) | SONAR_TOKEN, PACKAGES_READ_TOKEN (both optional; the scan step exits early when SONAR_TOKEN is empty) |
| `maven-release.yml` | java-version (default 25) | RELEASE_PLEASE_TOKEN (optional; the workflow uses GITHUB_TOKEN when it is absent) |

No workflow in this repo calls `maven-sonar.yml`. SonarCloud is optional. `maven-sonar.yml` skips with a notice when the caller has no `SONAR_TOKEN`.

Callers pin the workflows by tag series `workflows-v*`.

### Renovate preset

`default.json` defines the Renovate preset. Renovate resolves `github>sequeless/sequeless-build` to this file.

### Decisions

- **Artifact ID.** The parent is `sequeless-build-parent`, not `sequeless-parent`. The prototype's root POM used `sequeless-parent` before it adopted this parent.
- **Class files.** Plugins that read class files (dependency analysis, JaCoCo) must be new enough for the highest `maven.compiler.release` a consumer uses. Apps build at 25. The parent pins `maven-dependency-plugin.version` (:54) and `jacoco.version` (:61) at versions that read Java 25 class files.

### Component view

The diagram shows how the parent POM, workflows, Renovate preset and BOM reach libraries and hosts.

```mermaid
flowchart LR
  parent[sequeless-build-parent]
  workflows[Reusable workflows]
  preset[Renovate preset default.json]
  bom[sequeless-bom]
  contracts[bom-contracts]
  libs[Library repos]
  hosts[Host applications]
  parent --> libs
  workflows --> libs
  preset --> libs
  bom --> hosts
  contracts -.->|imports| bom
```

## Status

All three components are pre-1.0.

Release-please manages the versions of the three components below. Its manifest, `.release-please-manifest.json`, is the source of these versions.

| Component | Latest released version | Tag series |
|---|---|---|
| sequeless-build-parent | 0.1.3 | `sequeless-build-parent-v*` |
| sequeless-bom | 0.9.0 | `sequeless-bom-v*` |
| reusable workflows (.github component) | 0.1.4 | `workflows-v*` |

This repo defers Maven Central publication, and artifacts go to GitHub Packages.

### Direction

The issues below show the direction of this repo.

- Open: [#2 Dependency Dashboard](https://github.com/sequeless/sequeless-build/issues/2). Renovate reports pending updates and rate limits.
- Completed: [#71](https://github.com/sequeless/sequeless-build/issues/71) and [#77](https://github.com/sequeless/sequeless-build/issues/77). Both make the BOM contracts run against released store artifacts, using PostgreSQL 18 or the released SHACL port.
- Not planned: [#78](https://github.com/sequeless/sequeless-build/issues/78). The two PropertyRef records stay as they are. GitHub closed the issue as not planned.

Commit messages that cite sequeless-prototype #45 refer to a different repository.

### Release

Release sequence on push to main.

```mermaid
sequenceDiagram
  participant Dev as Maintainer
  participant GH as main branch
  participant RP as release-please
  participant GP as GitHub Packages
  Dev->>GH: push commit
  GH->>RP: release.yml calls maven-release.yml
  RP->>GP: check each manifest module (HTTP 404 means missing)
  RP->>GP: deploy missing modules with -Prelease
  Note over RP,GP: The workflow_dispatch path deploys only the parent at a deploy-tag.
```

A release deploys the modules it releases and any manifest module that GitHub Packages lacks. It uses two steps. `install -am` builds the upstreams locally. `deploy -pl` then deploys only the released and missing modules. A single `-am deploy` would also deploy upstream SNAPSHOTs and modules that are already published.

## Build and test

Prerequisites:

- JDK 25 or later.
- Maven 3.9.0 or later.
- A GitHub token with `read:packages`.

Maven needs that token for `maven.pkg.github.com`. Export it as `GITHUB_PACKAGES_TOKEN` before any `mvn` run. Let the `github` server read it:

```xml
<server>
  <id>github</id>
  <username>YOUR_GITHUB_LOGIN</username>
  <password>${env.GITHUB_PACKAGES_TOKEN}</password>
</server>
```

```bash
mvn verify
```

The parent runs `spotless:check` at `verify`. It rejects Java sources and POMs that do not match the formatter layout. To fix that, run `mvn spotless:apply`, then `mvn verify` again.

## Documentation

- Design: [#17 Build baseline across repos](https://github.com/sequeless/sequeless-prototype/issues/17)
- Publishing: [#18 Where to publish artifacts](https://github.com/sequeless/sequeless-prototype/issues/18) (its interim note supersedes the issue for now: GitHub Packages at `maven.pkg.github.com/sequeless/<repo>`, group `org.sequeless`; this repo defers Maven Central)
- Plan: [#23 Order of the extraction plan and how git history is kept](https://github.com/sequeless/sequeless-prototype/issues/23)
- Provenance: [PROVENANCE.md](PROVENANCE.md)
- Decisions: [docs/adr/](docs/adr/) holds the architecture decisions for this repository.

## Related repositories

- `sequeless-automation`: its modules take their parent POM from this repo.
- `sequeless-expression`: its modules take their parent POM from this repo.
- `sequeless-filter`: its modules take their parent POM from this repo, and this repo merged its build conventions.
- `sequeless-kernel`: its modules take their parent POM from this repo.
- `sequeless-knowledge`: its modules take their parent POM from this repo.
- `sequeless-ontology`: its modules take their parent POM from this repo, and its CI supplied the `-Dsonar.organization` argument.
- `sequeless-prototype`: its root POM takes the parent POM from this repo, and it hosts the design, publishing and plan issues.
- `sequeless-query`: its modules take their parent POM from this repo.
- `sequeless-store`: its modules take their parent POM from this repo.
- `sequeless-template`: a GitHub template whose modules take their parent POM from this repo.

## License

The [Apache License, Version 2.0](LICENSE) applies to this repo.
