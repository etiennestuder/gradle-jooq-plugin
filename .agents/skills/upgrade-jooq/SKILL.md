---
name: upgrade-jooq
description: >-
  Upgrade gradle-jooq-plugin to a new jOOQ version, together with H2 and the
  Develocity Gradle plugin, as one pull request with one commit per upgrade.
argument-hint: "[jOOQ version]"
disable-model-invocation: true
---

# Upgrade jOOQ

Upgrade jOOQ, H2 and the Develocity Gradle plugin, and open one pull request with one
commit per upgrade. All three go to their latest release, unless the invocation names a
jOOQ version.

## Ground rules

- Run autonomously: invoking this skill is the approval to commit, push and open the
  pull request. Wait for the user only where this skill says to stop.
- Do not touch the JAXB libraries.
- Do not change the version of gradle-jooq-plugin itself (`version` in `build.gradle`,
  `id 'nu.studer.jooq' version …` in examples and README). That belongs to release preparation.
- Start a new branch `upgrade-jooq-<version>` from the freshly fetched `origin/main`. If
  jOOQ is up to date, name it after the first dependency that is upgraded instead:
  `upgrade-h2-<version>` or `upgrade-develocity-<version>`.

## 0. Resolve the versions

Look up every version; never take one from memory.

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
A dependency is up to date only if every reference to it is. Versions pinned on purpose do
not count: the exceptions below, and the versions that tests set to differ from the default.
Dependabot bumps only the root build, so search the whole repository, not just the root
build. Skip the commit for an up-to-date dependency. If nothing needs upgrading, report that
and stop.

## 1. Commit: upgrade jOOQ

Find all references to the current version (`DEFAULT_VERSION` in `JooqExtension.java`,
which Dependabot does not bump) with `git grep -nF '<old>'`, then update these five groups:

1. **Build dependency** – `jooq` in `gradle/libs.versions.toml`.
2. **Production class** – `DEFAULT_VERSION` in
   `src/main/groovy/nu/studer/gradle/jooq/JooqExtension.java`.
3. **Func test class** – every reference in
   `src/test/groovy/nu/studer/gradle/jooq/JooqFuncTest.groovy`, including the expected
   dependency output of all editions. Versions that a test sets to differ from the
   default stay as they are.
4. **Examples** – every jOOQ version under `example/`, with one exception: never upgrade
   jOOQ in `example/specify_jooq_config_xml_schema_version/build.gradle`. Both its
   `useVersion` and its `version = …` stay on `3.20.1`.
5. **README**:
   - Default-version snippets (`version = '…'`, `version.set("…")`).
   - The `jOOQ <major>.<minor>.x` wording.
   - The `Configuration` class link (`blob/version-<version>/…`).
   - All `jooq-codegen-<xsd>.xsd` links. Use the newest XSD that is not newer than the
     target jOOQ version, and check that its URL returns HTTP 200. The XSD often lags
     behind jOOQ, and XSDs of unreleased versions can already be online.
   - Changelog, only if `DEFAULT_VERSION` changes: `+ Next - Upgrade to jOOQ <version>.`
     Replace `TBD` or an earlier `Upgrade to jOOQ …` sentence on the `Next` line, or
     append the sentence if there is neither; keep any other text on it. Leave released
     entries alone.
   - Exception: keep the two `useVersion '3.20.1'` / `useVersion("3.20.1")` snippets in the
     section on overriding the config XML schema version.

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

After each commit, run the tests on the default JDK, and on JDK 21 with the newest
Gradle 8 version of the matrix in `.github/workflows/gradle-build.yml`:

```bash
./gradlew build
```

```bash
./gradlew build -PtestJavaRuntimeVersion=21 -PtestGradleVersion=<newest 8.x>
```

On the final state, build **every** example, with no exceptions:

```bash
for e in example/*/; do
  ./gradlew -p "$e" build --no-scan -q >/dev/null 2>&1 && echo "OK   $e" || echo "FAIL $e"
done
```

Investigate every failed build, of the plugin or an example. If the upgrade cannot fix
it, stop and report it instead of opening the pull request.

## Pull request

Commit messages: `Upgrade to jOOQ <version>`, `Upgrade to H2 <version>` and
`Upgrade to Develocity Gradle plugin <version>`. If `DEFAULT_VERSION` did not change, a
jOOQ commit is `Update references to jOOQ <version>`.

Push the branch and create the pull request without waiting for approval of the draft.
Title it `The plugin uses jOOQ <version> by default`. If `DEFAULT_VERSION` did not
change, title it after what did. In the body:

- List one bullet per commit.
- State that the JAXB libraries and the version of gradle-jooq-plugin itself are unchanged.
- Add `Supersedes #<n>` for each open Dependabot PR that proposes the same or an older
  version of an upgraded dependency. Do not close those PRs – Dependabot does that.

Stop once the pull request is open. Merge only when asked, and keep the individual
commits (rebase merge).
