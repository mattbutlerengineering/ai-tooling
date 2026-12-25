# Evaluation: OpenRewrite

**Repo:** [openrewrite/rewrite](https://github.com/openrewrite/rewrite)
**Stars:** 3,630 | **Last updated:** 2026-08-04 (pushed) | **License:** Apache-2.0 (framework; some recipes differently licensed) | **Language:** Java (recipes run via Gradle/Maven plugins or Moderne CLI)
**Last verified:** 2026-12-25
**Last triaged:** 2026-12-25  <!-- triaged: bulk -->
**Dev loop stage:** Code Review & Quality / Dev Workflow — deterministic refactoring
**Layer:** Tooling/Infrastructure (auto-refactoring engine + recipe catalog; agent tool calls via Moderne MCP)

---

## What it does

OpenRewrite (by Moderne) is **an open-source automated refactoring ecosystem for source code** — "fast, repeatable refactoring for developers." It's an auto-refactoring engine that runs prepackaged, open-source **recipes** for common framework migrations, security fixes, and stylistic consistency, "reducing your coding effort from hours or days to minutes." It provides parsers and base recipes for **Java, Kotlin, Groovy, JS/TS, Python, and C#**, run via Gradle/Maven plugins (one recipe per repo) or, on the commercial **Moderne** platform, across thousands of repos at once. The key concept is the **Lossless Semantic Tree (LST)** — a type-aware model of source built per run; Moderne serializes LSTs for reuse and exposes them to **coding agents as pre-computed context, type-aware search, and OpenRewrite recipes as deterministic tool calls** (via Prethink, Trigrep, and a local MCP server) — "less token overhead and more accuracy than reading a codebase file by file."

## How we tested it

**Evidence:** MEASURED

**Hands-on, measured.** Installed it via Maven and ran `rewrite-maven-plugin:run` (`rewrite-maven-plugin`, recipes from `rewrite-testing-frameworks` and `rewrite-static-analysis`) on a purpose-built Java 17 fixture, and compared it against a plain `sed` arm on the same fixture, both scored by the same oracle (`mvn test`).

```bash
# fixture: 5 JUnit 4 test classes (2 tests each, @Before + static Assert.*) + 1 main class with
#   `x.equals("x") == true` and `new ArrayList<String>()`  -> baseline `mvn test`: 10 tests, 0 failures
mvn -B org.openrewrite.maven:rewrite-maven-plugin:run \
  -Drewrite.recipeArtifactCoordinates=org.openrewrite.recipe:rewrite-testing-frameworks:RELEASE,org.openrewrite.recipe:rewrite-static-analysis:RELEASE \
  -Drewrite.activeRecipes=org.openrewrite.java.testing.junit5.JUnit4to5Migration,org.openrewrite.staticanalysis.SimplifyBooleanExpression,org.openrewrite.staticanalysis.UseDiamondOperator
#   BUILD SUCCESS, 23.1s wall (cold recipe-jar fetch included); 7 files changed, +78/-61 lines
mvn -B test   # -> Tests run: 10, Failures: 0, Errors: 0 (now on junit-jupiter 5.14.5)
```

Result of the treatment arm: all 5 test classes moved to `org.junit.jupiter.api.{Test,BeforeEach}` and `Assertions.assertEquals` (the wildcard `Assert.*` import became a single named import), the `junit:junit:4.13.2` dependency was replaced by `junit-jupiter:5.14.5` in `pom.xml`, `== true` was removed, and `new ArrayList<String>()` became `new ArrayList<>()`. A second run from the same starting tree produced byte-identical output (`diff -r` clean on `src/` and `pom.xml`).

## Test design

- **Task/corpus:** the 7-file Java fixture above, built under `/tmp` for this run: JUnit 4 to 5 migration plus two style fixes. Disclosed in full by the command block; it is deliberately small.
- **Baseline:** a `sed` arm, no tool: four substitutions on imports and annotations plus a one-line `pom.xml` dependency swap.
- **Harness(es) tested:** standalone Maven plugin CLI. No agent harness was involved in either arm, and the Moderne MCP server was not run.
- **Metric:** `mvn test` pass count (oracle), files changed, lines changed, wall-clock, run-to-run determinism.
- **Reproduce:** the command block above, run from a clean copy of the fixture with Java 17 and Maven; the `sed` arm is `sed -i 's/org.junit.Test/org.junit.jupiter.api.Test/;s/org.junit.Before;/org.junit.jupiter.api.BeforeEach;/;s/@Before /@BeforeEach /;s/org.junit.Assert/org.junit.jupiter.api.Assertions/'` on the tests plus the dependency swap.

| Arm | Tests passing | Lines changed | Static-analysis fixes applied | Deterministic |
|-----|---------------|---------------|-------------------------------|---------------|
| Baseline (before) | 10/10 (JUnit 4) | 0 | 0 | n/a |
| `sed` | 10/10 (JUnit 5) | +73/-73 | 0 | yes |
| OpenRewrite | 10/10 (JUnit 5) | +78/-61 | 2 of 2 | yes (2 runs identical) |

## What worked

- **The migration passed the oracle with no hand edits.** 10/10 tests green on JUnit 5 after one command, the dependency swap included.
- **Deterministic.** Two runs from the same tree gave identical files.
- **Composable recipes.** The three recipes were chosen on the command line from two separate recipe artifacts; the two style recipes fired on exactly the two planted defects.
- **Reviewable output.** The plugin lists which recipe changed which file, so a reviewer can see why each edit happened.

## What didn't work or surprised us

- **The `sed` baseline matched it on the migration itself.** On this fixture the core JUnit 4 to 5 change was reproducible with four substitutions, so the measured advantage is the style recipes, import tidying and the dependency edit, not the migration. A fixture with `@RunWith`, `@Rule`, `ExpectedException` or Mockito runners would separate the two arms; this one does not.
- **Fixture is small and Java-only** (7 files, 1 build). Nothing here speaks to large repos, multi-module builds, Gradle, or the JS/TS, Python and C# parsers.
- **Needs a JVM and a build.** The cold run included downloading the recipe jars through Maven.
- **Moderne parts were out of reach.** The LST serialization, Trigrep, Prethink and the MCP agent tools are platform features and were not run.
- **The agent angle is unmeasured.** No model credentials were available, so recipes-as-tool-calls versus an LLM refactor was not compared.
- **Version note:** the migration picked `junit-jupiter` 5.14.5 itself; the recipe, not the author, chose the version.

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | agnostic | Build-plugin CLI an agent can shell out to; Moderne MCP server for tool calls | no |
| Codex (`codex`) | agnostic | Same CLI; MCP | no |
| Antigravity (`agy`) | agnostic | Same CLI; MCP | no |
| OpenCode (`opencode`) | agnostic | Same CLI; MCP | no |
| OMP (`omp`) | agnostic | Same CLI; MCP | no |
| Other agents | agnostic | Standalone Maven/Gradle plugin | yes (standalone CLI) |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + | 10/10 tests green after migration; both planted style defects fixed; no regressions on the fixture. |
| Speed | + | 23.1s wall for a 7-file migration including cold recipe fetch; the `sed` arm is faster to run but covered less. |
| Maintainability | + | Same output on a re-run; edits are attributed to named recipes. |
| Safety | neutral | Edits are local, in a clean git tree, and reviewable as a diff; not tested against hostile recipe jars. |
| Cost Efficiency | neutral | Open core, no tokens spent; a JVM toolchain is required, and the agent features sit behind Moderne. |
| Verifiability | + | The diff plus the unchanged test suite is a mechanical check; the plugin also names which recipe made each change. |

## Verdict

**discovery-log — tentative read** — Measured on a 7-file Java fixture: the recipes migrated JUnit 4 to 5 with 10/10 tests passing, applied both planted style fixes, and were byte-deterministic across two runs, in 23.1s. A four-line `sed` arm also passed 10/10 on the migration itself, so this fixture shows the tool works but does not show it beats a cheap baseline. A real read needs a messier migration corpus, a non-Java language, and the Moderne agent tools.

Compared to neighbors: **code-review** finds issues to fix; **sem** gives entity-level diffs; **serena** does LSP symbol-level edits. OpenRewrite's distinguishing pitch is **deterministic, type-aware, recipe-driven code transformation that agents can call as a tool.**

## Triage note

Left at `discovery-log`, not SKIPped (2026-12-25: a hands-on run followed; see "How we tested it"). The banding is a category error: `code-review` (STACK) finds
issues and `serena` (STACK) navigates code semantically, while OpenRewrite *executes* type-aware
transformations against a Lossless Semantic Tree. Nothing in STACK does deterministic refactoring,
so there is no incumbent for it to be redundant with.

The reason it is not a P0 candidate either is reach, not quality: the engine is JVM-centric, the
multi-language and multi-repo agent capabilities live in the commercial Moderne platform, and
bespoke refactors require authoring recipes. For a TypeScript-first stack the payoff is thin today.

Worth revisiting for the idea rather than the tool — recipes exposed as *deterministic tool calls*
is the right shape for large mechanical migrations, and it is the answer to file-by-file LLM
refactoring being both stochastic and token-expensive.

_Triaged 2026-08-04 by the P2 challenger band ([#267](https://github.com/mattbutlerengineering/ai-tooling/issues/267))._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [openrewrite](https://github.com/openrewrite/rewrite) | framework | Deterministic automated refactoring engine (Apache-2.0, by Moderne) — runs/authors type-aware recipes over a Lossless Semantic Tree for framework migrations, security fixes, and style across Java/Kotlin/Groovy/JS-TS/Python/C#; agents call recipes as deterministic tool calls (Moderne MCP) | Large-scale migrations/fixes are slow and error-prone by hand, and LLM refactors are non-deterministic; want repeatable, type-aware code transformation | code-review, sem, serena |
