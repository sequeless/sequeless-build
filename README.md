# sequeless-build

Build conventions for the Sequeless repos: a parent POM with no Spring, reusable GitHub workflows,
a Renovate preset, and the BOM (for hosts only).

- Design: [#17 Build baseline across repos](https://github.com/sequeless/sequeless-prototype/issues/17)
- Publishing: [#18 Where to publish artifacts](https://github.com/sequeless/sequeless-prototype/issues/18)
  (its interim note supersedes the issue for now: GitHub Packages at `maven.pkg.github.com/sequeless/<repo>`,
  group `org.sequeless`; this repo defers Maven Central)
- Plan: [#23 Order of the extraction plan](https://github.com/sequeless/sequeless-prototype/issues/23)
- Provenance: [PROVENANCE.md](PROVENANCE.md)

## Purpose and audience

This repo holds the build conventions for Sequeless library repos and the BOM for host applications.
Library repos inherit the parent POM. Host applications import the BOM.

## Status

Release-please manages the versions of the three components below.

| Component | Latest released version | Tag series |
|---|---|---|
| sequeless-build-parent | 0.1.3 | `sequeless-build-parent-v*` |
| sequeless-bom | 0.9.0 | `sequeless-bom-v*` |
| reusable workflows (.github component) | 0.1.4 | `workflows-v*` |

This repo defers Maven Central publication, and artifacts go to GitHub Packages.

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

### Reusable workflows

| Workflow | Inputs | Secrets |
|---|---|---|
| `maven-ci.yml` | java-version (default 25), maven-args (default verify) | PACKAGES_READ_TOKEN (optional) |
| `maven-codeql.yml` | languages (default ["java-kotlin"]), java-version | PACKAGES_READ_TOKEN (optional) |
| `maven-sonar.yml` | java-version, sonar-organization (default sequeless) | SONAR_TOKEN, PACKAGES_READ_TOKEN (both optional; the scan step exits early when SONAR_TOKEN is empty) |
| `maven-release.yml` | java-version (default 25) | RELEASE_PLEASE_TOKEN (optional; the workflow uses GITHUB_TOKEN when it is absent) |

No workflow in this repo calls `maven-sonar.yml`.

Callers pin the workflows by tag series `workflows-v*`.

### Renovate preset

`default.json` defines the Renovate preset. Renovate resolves `github>sequeless/sequeless-build` to this file.

## Diagrams

Component view of the contracts.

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

## Direction

The issues below show the direction of this repo.

- Open: [#2 Dependency Dashboard](https://github.com/sequeless/sequeless-build/issues/2). Renovate reports pending updates and rate limits.
- Completed: [#71](https://github.com/sequeless/sequeless-build/issues/71) and [#77](https://github.com/sequeless/sequeless-build/issues/77). Both make the BOM contracts run against released store artifacts, using PostgreSQL 18 or the released SHACL port.
- Not planned: [#78](https://github.com/sequeless/sequeless-build/issues/78). The two PropertyRef records stay as they are. GitHub closed the issue as not planned.

The BOM pins released versions. Renovate updates the pins, and release-please releases each new BOM version.

Commit messages that cite sequeless-prototype #45 refer to a different repository.

## Modules

| Module | Artifact | Released |
|---|---|---|
| `sequeless-build-parent` | `org.sequeless:sequeless-build-parent` | yes |
| `sequeless-bom` | `org.sequeless:sequeless-bom` | yes |
| `bom-contracts` | test only | never deployed |
| (root) | aggregator | never |

## Decisions recorded here

- **Artifact ID.** The parent is `sequeless-build-parent`, not `sequeless-parent`, because the
  prototype's root POM already uses `sequeless-parent`.
- **Targeted deploy.** The release deploys only the released modules, in two steps: `install -am`
  to build upstreams locally, then `deploy -pl <released>`. A single `-am deploy` also deploys
  upstreams that are SNAPSHOTs or already published (corrects sequeless-prototype #17 §4).
- **Class files.** Plugins that read class files (dependency analysis, JaCoCo) must be new enough
  for the highest `maven.compiler.release` a consumer uses. Apps build at 25. The parent pins the
  dependency plugin and JaCoCo at versions that read Java 25 class files. Search `sequeless-build-parent/pom.xml` for `maven-dependency-plugin.version` and `jacoco.version`.

## Consuming

Add the GitHub Packages repository to your root POM. You need a token, even for public packages.

```xml
<repositories>
  <repository>
    <id>github</id>
    <url>https://maven.pkg.github.com/sequeless/*</url>
  </repository>
</repositories>
```

Use server ID `github` in `~/.m2/settings.xml`.

## Local setup

Maven needs a token with `read:packages` for `maven.pkg.github.com`. Export it as `GITHUB_PACKAGES_TOKEN`
before any `mvn` run, and let the `github` server read it:

```xml
<server>
  <id>github</id>
  <username>YOUR_GITHUB_LOGIN</username>
  <password>${env.GITHUB_PACKAGES_TOKEN}</password>
</server>
```

The parent runs `spotless:check` at `verify`. It rejects a POM that does not match the formatter layout.
To fix that, run `mvn spotless:apply`, then `mvn verify` again.

SonarCloud is optional. `maven-sonar.yml` skips with a notice when the caller has no `SONAR_TOKEN`.
