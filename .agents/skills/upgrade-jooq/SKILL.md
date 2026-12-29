---
name: upgrade-jooq
description: >-
  Upgrade gradle-jooq-plugin to a new jOOQ version, together with H2 and the
  Develocity Gradle plugin, as one pull request with one commit per upgrade.
  Runs only when the user invokes it explicitly.
argument-hint: "[jOOQ version]"
disable-model-invocation: true
---

# Upgrade jOOQ

Upgrade jOOQ (default: the latest release), H2 and the Develocity Gradle plugin,
and open one pull request with one commit per upgrade. H2 and the Develocity Gradle
plugin always go to their latest release.

Run autonomously: invoking this skill is the approval to commit, push and open the
pull request. Wait for the user only where this skill says to stop.

Use the jOOQ version named in the invocation, if any.

## Ground rules

- Verify every version against its repository. Never take one from memory.
- Do not touch the JAXB libraries.
- Do not change the version of gradle-jooq-plugin itself (`version` in `build.gradle`,
  `id 'nu.studer.jooq' version …` in examples and README). That belongs to release preparation.
- Work on a new branch `upgrade-jooq-<version>` in its own worktree, based on the
  freshly fetched `origin/main`. Leave the main checkout untouched.

## 0. Resolve the versions

| What | Source (`<release>` element) |
|---|---|
| jOOQ | `https://repo1.maven.org/maven2/org/jooq/jooq/maven-metadata.xml` |
| H2 | `https://repo1.maven.org/maven2/com/h2database/h2/maven-metadata.xml` |
| Develocity Gradle plugin | `https://plugins.gradle.org/m2/com/gradle/develocity/com.gradle.develocity.gradle.plugin/maven-metadata.xml` |

Check the minimum JDK of the target jOOQ version (open source edition) in the
[JDK support matrix](https://www.jooq.org/download/support-matrix-jdk). If it is higher
than the toolchain in `build.gradle`, stop and ask: raising the Java baseline is a
separate decision.

Report current and target versions, then continue without waiting for confirmation.
Skip the commit for a dependency that is already up to date.

## 1. Commit: upgrade jOOQ

Find all references to the current version (from `gradle/libs.versions.toml`) with
`git grep -nF '<old>'`, then update these five groups:

1. **Build dependency** – `jooq` in `gradle/libs.versions.toml`.
2. **Production class** – `DEFAULT_VERSION` in
   `src/main/groovy/nu/studer/gradle/jooq/JooqExtension.java`.
3. **Func test class** – every reference in
   `src/test/groovy/nu/studer/gradle/jooq/JooqFuncTest.groovy`, including the expected
   dependency output of all editions.
4. **Examples** – every jOOQ version under `example/`, with one exception: keep
   `useVersion '3.20.1'` in `example/specify_jooq_config_xml_schema_version/build.gradle`.
   The `version = '…'` in that file is upgraded as usual.
5. **README**:
   - Default-version snippets (`version = '…'`, `version.set("…")`).
   - The `jOOQ <major>.<minor>.x` wording.
   - The `Configuration` class link (`blob/version-<version>/…`).
   - All `jooq-codegen-<xsd>.xsd` links. Use the newest XSD that is not newer than the
     target jOOQ version, and check that its URL returns HTTP 200. The XSD often lags
     behind jOOQ, and XSDs of unreleased versions can already be online.
   - Changelog: `+ Next - Upgrade to jOOQ <version>.` Replace `TBD`; keep any other
     text already on the `Next` line. Leave released entries alone.

Keep the two `useVersion '3.20.1'` / `useVersion("3.20.1")` snippets in the README
section on overriding the config XML schema version. They are fixed examples.

## 2. Commit: upgrade H2

Update every explicit H2 version – build, tests, examples, README and anywhere else:

```bash
git grep -nE "com\.h2database:h2:[0-9]|^h2 *= *\""
```

Dependencies without a version (managed by Spring Boot) stay as they are.

## 3. Commit: upgrade the Develocity Gradle plugin

Update every version – root and example settings files, README and anywhere else:

```bash
git grep -nE "com\.gradle\.develocity.*version"
```

Leave other settings plugins alone.

## Verify

After the jOOQ and H2 commits:

```bash
./gradlew build --no-scan
```

On the final state, build **every** example, with no exceptions:

```bash
for e in example/*/; do
  ./gradlew -p "$e" build --no-scan -q >/dev/null 2>&1 && echo "OK   $e" || echo "FAIL $e"
done
```

Investigate every failure and report it; do not open the pull request with an
unexplained one.

## Pull request

Commit messages: `Upgrade to jOOQ <version>`, `Upgrade to H2 <version> …`,
`Upgrade … to Develocity Gradle plugin <version>`.

Push the branch and create the pull request. Follow the conventions of the `create-gh-pr`
skill if available, but do not wait for approval of the draft. In the body:

- List one bullet per commit.
- State that the JAXB libraries and the version of gradle-jooq-plugin itself are unchanged.
- Add `Supersedes #<n>` for each open Dependabot PR that proposes the same or an older
  version of an upgraded dependency. Do not close those PRs – Dependabot does that.

Stop once the pull request is open. Merge only when asked, and keep the individual
commits (rebase merge).
