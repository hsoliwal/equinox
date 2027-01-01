# Start here: M3 and MOP in one page (owner, 2026-12-20)
<!-- MOP-SIMPLE-CORE-PREAMBLE-2026-12-20-1 -->
<!-- MOP-ONE-SCOPE-PER-LLM-PASS-2026-12-20-1 -->
<!-- MOP-STUB-LOG-FILL-2026-12-20-1 -->
<!-- MOP-LOCAL-CHROME-LLM-2026-12-20-1 -->
<!-- MOP-EASE-RECORD-2026-12-20-1 -->

Everything else in this file is detail. **LDD (SYNEXIA-LDD-PROGRESSIVE-SCAFFOLDING-1):** Start from a chat prompt or TODO as a candidate, not an approved contract. Seal the public contract and scope, scaffold top-down (repository → project → module → package → file → class → method; inventory imports and caller/callee edges), and log each down/up review handoff and bounded observed behavior. Atomize and patternize only when behavior, effects and public interfaces are preserved. Fold code and docs upward after independent diff, lint, compile, tests and runtime checks; missing evidence stays NOT_RUN. Keep raw logs and exact source pins; MOP/M3 and CPULLM summaries are navigation only. No stub, summary, unchecked dependency or model output can approve promotion. This applies to repository, nested project and agent guidance without overriding stricter rules. The work itself is one loop:

1. **Pick one unit:** a file, package, module, project or recipe, at a pinned revision. One LLM
   pass works on one unit and never edits a file outside it.
2. **Pack it:** the unit's bytes and hashes, its parent's public contract, the rules that apply,
   the gates, and earlier evidence for the same input.
3. **Run one pass:** an existing recipe first, the local Chrome model next, a larger model only for
   what is left. A model answer is only a candidate; the gates decide. New code/refactoring/bugs:
   recipe-scaffold missing call-logging stubs or test-only debug probes: WHAT, HOW, WHY, IN, OUT,
   EFFECTS, COST and EXAMPLES. Driver runs them; reproduce red, drill down to first divergence;
   fill/fix one method or file from logs through a recipe. Unresolved stubs HOLD, never fake success.
4. **Gate it:** a gate that did not run, for any reason (not configured, skipped, no runner), has
   the result NOT_RUN: never FAIL, never PASS. Other results are PASS or FAIL. Run diff, lint,
   compile, tests, runtime, in that order, never failing fast (Maven `-fae`).
5. **Record it:** if this input and pass were already recorded, reuse that result instead of
   rerunning; otherwise keep the new one. Summarize a log cheapest first: compiler codes first,
   then CAESAR goal classes, regex rules, Luhn ranking, and a model last.
6. **Widen** to the parent unit only when every child passed.

Recipes do two things to the code they read: they atomize it and patternize it. The same hand edit
in more than two units becomes a recipe. A recipe bug is fixed in the recipe, with a JUnit that
fails before the fix and passes after; the fixed recipe then runs on every copy of the bug, and a
second run on its own output changes nothing.
Agents: one session commits; each helper prepares one unit's candidate and never commits. Model
sessions and worker threads come from the measured CPU, RAM, GPU and VRAM, never a fixed number.
Kept easy on purpose: each way M3 was made easy for LLMs is recorded with its reason. Add to it;
never remove without the owner's dated decision. This page stays first and under 40 lines.

Full rules: owner invariants SYNEXIA-MOP-SIMPLE-CORE-1, SYNEXIA-MOP-ONE-SCOPE-PER-LLM-PASS-1,
SYNEXIA-MOP-STUB-LOG-FILL-1 and SYNEXIA-MOP-LOCAL-CHROME-LLM-1, kept with `tools/mop/mop.py` in the
owner's private Synexia workspace. This repository's own rules, licences and history stay in force;
never rebase or force-push the default branch; licensing is the owner's call. Policy record only:
not evidence that any code here has been processed or verified.

## Fix bugs from the log (owner, 2026-12-25)
<!-- MOP-LOG-FIRST-FIX-2026-12-25-1 -->
Bugs are fixed with the same drill-down logging that scaffolds new code. Reproduce the failure
(red) on the pinned revision in a scratch copy. Add test-only debug probes, log lines at the failing
unit's boundaries: entry, exit, each branch, each input and output, each dependency call. Rerun
only the failing case and summarize its log cheapest first. Fix at the first divergence, the first
logged line that breaks the contract: in the owning recipe or unit, entering the source only
through a recipe, with a test that fails before the fix and passes after. Keep the log and its
summary as evidence; remove the debug-only lines before review. A log line never changes behavior.
Unresolved stubs HOLD, never fake success. Full rule: owner invariant SYNEXIA-LDD-1,
sections 11 and 12, kept with the invariants above.

# Eclipse Equinox - Agent Instructions

## Clean output rule (owner directive, 2026-11-14) - read first

This rule overrides any older text in this file.

- This fork is clean output: one coherent Eclipse Equinox repository. M3 work lives
  inside the project's own classes and packages, written the way the project
  writes its code. It is not stamped across folders.
- Do not add `m3/`, `.m3/`, `docs/m3/` or `tools/m3*` folders.
- Do not add any of the following. They belong in `hsoliwal/com.synexia`, the
  convergence workspace:
  - qualification bundles;
  - evidence, receipts and benchmark tables;
  - work orders;
  - donor copies;
  - recipe sources or recipe resources.
- Do not add parallel `M3`-prefixed types or `*.m3` packages where an existing
  class owns the behaviour. Change that class in place, keep it internal unless
  the owner admits new API, and follow the project's naming.
- A pull request here contains only the product change, plus its tests in the
  project's own test layout. Put the proof material in the paired `com.synexia`
  pull request and link to it.
- This fork's merged pull-request history shows the intended direction.



Guidance for AI agents building, testing and changing this repository (Tycho/Maven based).

## Rules

* Always use Maven (`mvn`), online, with `package` or `verify`. Never `compile` only, never `-o`, no hand-rolled `javac`/`java -jar`.
* Use JDK 25 for Maven (see "Java version").
* Always pass `-Dtycho.baseline.replace=none` when you want to see your own changes (see "Baseline replacement").
* Tests run in the `verify` phase, `mvn test` prints no `Tests run:` line.
* Redirect Maven output to a file and grep it; a run prints very long `Resolving MavenDependencyRoots` lines, filter them with `grep -v MavenDependencyRoots`.
* Add `-am` (or list both modules with `-pl a,b`) when a test must see your changes in another bundle of this repository (see "Building single modules").
* If your change has no effect: check `mvn -v`, that `replaced with the baseline` does not occur in the log, that the changed bundle is in the `Reactor Summary`, and that a `Tests run:` line for your class exists.
* The first build needs network access (target platform, Maven Central, `https://repo.eclipse.org/content/repositories/eclipse/`).

## Quick start (commands)

```sh
export JAVA_HOME=<path to a JDK 25>      # confirm with the "Java version" line of `mvn -v`
LOG=${TMPDIR:-/tmp}/build.log
# Build one bundle, no tests:
mvn -B -pl bundles/<bundle> package -DskipTests -Dtycho.baseline.replace=none
# Run one test class:
mvn -B -pl bundles/org.eclipse.equinox.preferences.tests -am verify \
    -Dtest=PreferenceMetadataTest -Dsurefire.failIfNoSpecifiedTests=false -Dtycho.baseline.replace=none \
    > $LOG 2>&1; grep -v MavenDependencyRoots $LOG | grep -n "Tests run:\|BUILD\|ERROR" | tail -30
# Did Tycho throw away my changes? Must print 0:
grep -c "replaced with the baseline" $LOG
```

## Repository overview

Eclipse Equinox contains the OSGi core framework implementation (`org.eclipse.osgi`), implementations of OSGi services (Log, Configuration Admin, Metatype, Preferences, User Admin, Event Admin, Coordinator, ...), the Eclipse extension registry/preferences/common runtime, the native launcher and executable, and the OSGi TCK runners.

```
bundles/     OSGi bundles (mostly pomless: Tycho derives the build from MANIFEST.MF / bnd.bnd + build.properties; a few keep an explicit pom.xml)
  org.eclipse.osgi/                    core framework (bnd.bnd based)
  org.eclipse.equinox.*/               service implementations
  *.tests, org.eclipse.equinox.cm.test test bundles
features/    Eclipse features, incl. org.eclipse.equinox.executable.feature (native launcher sources, own README.md)
releng/      Oomph setup, tcks.target (target platform for TCK runs)
docs/        Jekyll site
```

The root `pom.xml` lists modules in profiles: `full-build` (default, everything; disable with `-Dskip-default-modules=true`) and a smaller module set for the TCK build.
`org.eclipse.equinox.region.tests` is commented out there (bug 470000), so `-pl bundles/org.eclipse.equinox.region.tests` fails with `Could not find the selected project in the reactor`.

## Java version

* Build with JDK 25, as Jenkins does and as more Eclipse bundles require; Tycho 5.x itself needs at least JDK 21.
  Maven uses `JAVA_HOME` (when set) rather than the `java` on the `PATH`, so check `mvn -v`.
* With JDK 17 Maven fails within seconds, before building anything (`BndProjectMapping ... has been compiled by a more recent version of the Java Runtime (class file version 65.0)`).
* Bundles are compiled and tested with the JDK running Maven.
  CI and Jenkins additionally pass `-Pbree-libs` (compile against the bundle's required execution environment via the machine-specific `~/.m2/toolchains.xml`); locally it is only needed for BREE-specific compile errors.

## `.mvn` configuration (picked up automatically from the repo root)

* `.mvn/extensions.xml`: registers the `tycho-build` core extension (that is why bundles need no `pom.xml`); the plugin version comes from the parent POM.
* `.mvn/maven.config` contains `-Pbuild-individual-bundles` and `-Dtycho.localArtifacts=ignore`.
  * `build-individual-bundles` adds the `eclipse-hosted` repository (`repo.eclipse.org`) so the parent POM can be found; everything not in the reactor comes from the target platform (I-build).
  * `tycho.localArtifacts=ignore`: Tycho ignores artifacts of this repo previously installed in `~/.m2`, so `mvn install` of A followed by `mvn -pl B` does not make B see A. Both must be in the same reactor invocation.
* There is no `.mvn/jvm.config`.
* Do not edit these files to work around problems; pass `-D`/`-P` options instead.

## Building single modules

* The root `pom.xml` has `<relativePath>../eclipse-platform-parent</relativePath>`, which does not exist in a standalone checkout, so the parent POM comes from the local Maven repository or `repo.eclipse.org` (SNAPSHOT, may be stale).
* `mvn -pl <module> -am ...` builds the module plus all upstream modules of this repo from source.
  `-pl bundles/org.eclipse.equinox.preferences.tests -am` builds osgi, common, registry, preferences, preferences.tests (about 25 s for a single test class).
* Without `-am`, dependencies on other bundles of this repo are **released I-build binaries from the target platform**, not from your working tree.
  Use `-am` (or `-pl a,b`) whenever the test depends on a change in another bundle.
* With `-am` and `-Dtest=X`, upstream modules without a matching test fail the build (`No tests matching pattern ...`), so add `-Dsurefire.failIfNoSpecifiedTests=false`.
* Whole-repo `mvn clean verify` is what CI runs and is slow; `-Dskip-default-modules=true` restricts it to the TCK module set.
* Native launcher binaries (`features/org.eclipse.equinox.executable.feature`) need the `equinox.binaries` repository; override its location with `-Dequinox.binaries.loc=...` or `EQUINOX_BINARIES_LOC` as CI does.
  See the feature's `README.md`.

## Baseline replacement (the main trap)

Symptom: build is green but your change is not in the jar, the tests, or the product that depends on it.

Cause: the parent POM configures `tycho-p2-plugin` with `baselineRepositories` and `tycho.baseline.replace=all`.
In `package` Tycho looks up each bundle by id and version in the baseline (the I-build repository).
If the same `major.minor.micro` exists there, the freshly built jar (and the `-sources` jar) is silently overwritten with the baseline jar, even on a plain `package` of a single bundle:

```
[INFO] MavenProject: org.eclipse.platform:org.eclipse.equinox.preferences:3.12.200-SNAPSHOT @ ...
    The main artifact has been replaced with the baseline version.
    The following attached artifacts have been replaced with the baseline version: [sources]
```

Diagnose: `grep -n "replaced with the baseline\|No baseline version" $LOG`.

Fix, pick one:

1. `-Dtycho.baseline.replace=none` on the command line.
   The log then shows `[WARNING] ... baseline and build artifacts have same version but different contents`, which is harmless.
2. Bump the bundle version (`Bundle-Version` in `META-INF/MANIFEST.MF`, also for `org.eclipse.osgi`).
   The log then shows `No baseline version ...` and your jar is kept.
   Do this only if the bump belongs to the change (`pr-checks.yml` enforces increments for changed bundles); never only to make a local run work.

Does NOT work: `-Dtycho.baseline=disable` (the parent POM hard-codes `<baselineMode>warnCommon</baselineMode>`), `mvn clean`, `-U`, `mvn install` or wiping `~/.m2` (it is not a stale cache).

Never commit `-Dtycho.baseline.replace=none` into a POM or `.mvn` file; CI relies on the baseline.

## Running tests

* Test bundles are `*.tests` (and `org.eclipse.equinox.cm.test`), packaged as `eclipse-test-plugin`; tests run in `verify`.
* Single class: `-Dtest=<SimpleClassName>`.
* Proof that tests ran: a line like `Tests run: 6, Failures: 0, Errors: 0, Skipped: 0` in the log; reports are in `<bundle>/target/surefire-reports`.
* The GitHub `build.yml` build and TCK jobs run with `-Dmaven.test.failure.ignore`; locally a failing test fails the build.
* OSGi TCK, per bundle (~15 s for `org.eclipse.equinox.preferences`):
  `mvn -B -pl bundles/org.eclipse.equinox.preferences verify -Pbree-libs -Ptck`.
  Results: `<bundle>/target/tck-results/TEST-*.xml`.
  CI runs all TCKs with `-Pbuild-individual-bundles -Pbree-libs -Ptck -Dskip-default-modules=true`; TCKs need a JavaSE-17 toolchain (see `pom.xml`).
* UI/native/network tests may need a display or internet; judge failures by whether they relate to your change.

## CI

* `.github/workflows/build.yml`: `clean verify` with `-Papi-check -Dcompare-version-with-baselines.skip=false -Dmaven.test.failure.ignore=true -Dnative=<ws>.<os>.x86_64 -Dequinox.binaries.loc=...` on Linux/Windows/macOS, plus a TCK job.
  Needs full git history (`fetch-depth: 0`, required by the jgit timestamp provider) and `libgtk-3-dev` on Linux.
* `Jenkinsfile`: `mvn clean verify` with `-Pbree-libs -Papi-check -Pjavadoc` on JDK 25, plus on-demand native launcher builds (`LBv<maj>-<min>` tags) that commit binaries to `equinox.binaries`.
* `pr-checks.yml`: freeze period, no merge commits, version checks; the Eclipse Equinox Bot pushes `Version bump(s) for <release> stream` commits.
* A changed bundle with comparator errors needs its qualifier forced: append a line to the bundle's `forceQualifierUpdate.txt` (see commit `04cb8e97d`).

## Code and commit style

Follow the surrounding code first; keep every change small and focused on the task.

* **Commits:**
  * Do not commit on your own initiative.
    Finish the task and suggest a commit message (subject and body) instead.
    If asked to commit, let the user review the message first unless they said to go ahead.
  * Subject: imperative, <= ~72 characters, no trailing period, no prefix (history: `Ship extension point schemas in binary builds`, `Fix potential deadlock in ServiceLoaderMediatorHook.preFindClass()`); `[RelEng]` is used for workflow/infra changes.
  * Body: explain *why* (problem, motivation), not what the diff does; wrap at ~72 characters; reference issues as `Fixes https://github.com/eclipse-equinox/equinox/issues/<n>` (or the full URL of another repository's issue).
  * One logical change per commit, no unrelated formatting.
  * Non-committers need a `Signed-off-by:` trailer (Eclipse Contributor Agreement, see `CONTRIBUTING.md`).
  * AI disclosure: end with `Assisted-by: <Provider> <Model-Family> (<Version/ID>)`, e.g. `Assisted-by: Anthropic Claude Code (claude-opus-5-5)` as used in this repo's history.
    Add other trailers such as `Co-authored-by:` only if the user or your tooling requires it.
* **Java:** tabs for indentation, Eclipse formatter settings in each bundle's `.settings`, lines generally <= 120 characters, do not reformat untouched code.
  Eclipse-owned files keep their EPL-2.0 header with `SPDX-License-Identifier: EPL-2.0`; update the copyright year range of files you modify.
  Never alter license or copyright notices of third-party code (e.g. imported OSGi/Felix sources).
  Use public or package-private top-level types instead of inner classes/interfaces/records (project preference).
* **Javadoc and comments:** short; one or two sentences on what a method does and anything non-obvious.
  Comment *why*, never *what*; no commented-out code.
  Public API needs Javadoc and `@since`.
* **API and versions:** this repo is the OSGi reference implementation; do not break public API or OSGi spec behavior.
  Use `-Papi-check` when touching exported packages (CI does).
  Version bumps follow release streams or API changes (see "Baseline replacement"); do not bump drive-by.
  Manifests: Import/Export-Package must be accurate; use `bnd.bnd` where a bundle already has one.
* **Tests:** add or adjust a focused test in the matching `*.tests` bundle (JUnit 4 and 5 coexist; follow the neighbouring tests); never weaken or delete tests to make a build pass.
* **Hygiene:** `target/`, `bin/`, `.polyglot.*`, `.tycho-consumer-pom.xml` are git-ignored; do not commit build logs or stray files.
  Check `git status` before finishing.
* **Markdown:** start each sentence on a new line (easier review/diff); pad tables so they are readable as plain text.

## Generative AI (Eclipse Foundation guidelines)

This project follows the [Eclipse Foundation Generative AI usage guidelines](https://www.eclipse.org/projects/handbook/#genai).
The human committer stays responsible for everything that is contributed; make that easy for them:

* **Transparency:** disclose AI involvement with the `Assisted-by:` commit trailer (format above).
  For new files that are largely or entirely AI-generated, ask the user whether the handbook's header with the "AI Disclosure" note (`SPDX-License-Identifier: EPL-2.0 and CC0-1.0`) should be used; the copyright holder is the responsible human, never invent a name.
* **Verification:** output must be reviewable and verified.
  Run the relevant tests (see above), do not claim success without evidence, and say what you did not verify.
* **IP cleanliness:** do not copy code from other projects or from memory of other sources; write it yourself or stop and ask.
  Do not add third-party dependencies, bundled libraries or binaries without the user's explicit agreement; they require IP due diligence.
* **Confidentiality:** no secrets, credentials, personal data or other confidential content in code, commits, logs or issues.
* **No autonomous publishing:** do not push, open or merge pull requests, or write to issue trackers on your own; a human reviews and submits.

## References

* OSGi specifications https://docs.osgi.org/


## Additive historical-convergence owner directive (2026-11-18)

Before every merge or API change, inspect all accessible Git ancestry to its oldest roots, historical branches, tags, and paginated open, merged, rejected and closed PRs including head/merge refs. Compare actual before/after owner file and member/atom source, tests, behavior, performance and native/VM contracts; ancestry-only merges may have lost code. Catalogue bad commits and restore proven capabilities additively, without rewriting develop history.

Select best-of-best correct atoms and combine compatible implementations into an additive superset. Preserve original public APIs, ABI, reflection/serialization, concurrency, UI threading and ownership, performance/resource guarantees and existing tests. Reusable recipes, source history-loss evidence and patternization are owned by `hsoliwal/com.synexia`; receiving product repositories retain eligible postimages and tests.

Prefer Apache-2.0 only for original contributions with sufficient rights. Keep all inherited licenses, GPL/EPL/Apache exceptions, attributions, notices and source lineage. Independently implementing an abstract algorithm can be lawful, but an LLM's code translation is not a license or copyright bypass; check applicable patents.

Record exact audit date/commit and exhaustive root/ref/PR/source coverage in `hsoliwal/com.synexia/docs/M3-SCALE/invariants/SYNEXIA-HISTORY-REVIEW-LAST-CHECKED.tsv`. Label partial scans PARTIAL and never assert complete review without executed proof.


## Superset merge and history-audit rule (2026-11-18)

Read [.github/MERGE_RULE.md](.github/MERGE_RULE.md) before changing an existing implementation or integrating any branch or PR.
Preserve the supported additive API/behavior superset and select implementations by correctness, predictability, measured performance, then elegance.
Audit all reachable history back to every root, all branches/tags and all PR states for lost code or regressions; preserve append-only history.
Record actual UTC coverage and remaining work in [.github/HISTORY_AUDIT.tsv](.github/HISTORY_AUDIT.tsv); policy installation is not a completed source-history audit.
Prefer verified Apache-2.0 sources and independent implementations while preserving all existing third-party rights; LLM rewriting does not remove license obligations.
Detailed private recipe/proof records remain in canonical Synexia; the compact local policy and checkpoint make the rule discoverable here.
<!-- MERGE-SUPERSET-HISTORY-20261118-2 -->

## MOP SDK cross-repository agent read gate (2026-11-18)
<!-- MOP-AGENT-2026-11-18-1 -->
Before any source analysis, refactor, PR, merge, licensing decision, or history checkpoint, also read [AGENT.md](AGENT.md). It governs bidirectional atomization/patternization, documented contract-sealed atoms, additive best-of-best API supersets, complete available-history loss checks, dated last-verified proof, Apache-2.0 eligibility and upstream rights. Existing stronger project-specific and locked-canon constraints remain in force. Installation of this pointer does not establish that a source or historical audit has run.

<!-- m3scale-mop-lock:begin -->
## M3Scale protocol for Machine-Oriented Programming

M3Scale is the scaffolding protocol for Machine-Oriented Programming. FLLDCIM is how the machine moves through it. Apply this protocol to source transformations in this repository.

1. Inventory the project, module, package, file and code element. Identify the observable contract before editing. Extract cohesive private atoms where the caller can compose them while preserving results, effects, evaluation order, exceptions and resource ownership.
2. Prepare independent files in parallel from a sealed baseline. Apply passes serially within each file. Give each pass a bound and record its fixed point, refusal or remaining obligation.
3. Resolve dependencies and affected consumers, including same-package calls and relevant runtime bindings. Use normalized logic hashes, structural hashes and SimHash to nominate reuse. Record pattern roles and the evidence for substitution.
4. Before accepting the combined edits, check each consumer assumption against its provider’s declared guarantees. Bind the combined verification result to the exact source revisions and dependency context. Hold changes with stale or incomplete evidence. Use the repository’s existing review and verification gates for publication.

Policy ID `SYNEXIA-MOP-SDK-CORE-INVARIANTS-1`. Canonical clause SHA-256 `9e649643fd9672b47f0536c4df4394f7bf4b25cce39c4513ae2f439527e80a73` at Synexia revision `43223a4d8673a6c9325de94c28685ee19d27f562`. This local instruction records adoption. Verification of a particular transformation requires its own evidence.
<!-- m3scale-mop-lock:end -->

## Priority 0 — M3Scale / Machine-Oriented Programming code-entry invariant (owner-locked 2026-12-06)

Every change that enters this repository follows owner invariant **SYNEXIA-OWNER-LOCK-M3SCALE-MOP-1**, kept in the private Synexia convergence workspace. M3Scale is the scaffolding protocol for Machine-Oriented Programming, and FLLDCIM is how the machine moves through it.

- **Downward:** project → module → package → file → code element. Extract cohesive behavior into private atoms so each upstream method reads as a composition of private and public atoms, and keep its contract unchanged. Cohesion matters more than line count.
- **Across:** independent files may be transformed in parallel. The unit of independence is the **sealed contract**: API/ABI, behavior, exceptions, state, ordering, concurrency, serialization and resources. A change that crosses it is widened to the parent and verified there.
- **Upward:** rebuild dependencies from imports, then resolved symbols, then runtime evidence. Exact, normalized-logic, structural and SimHash fingerprints nominate reuse candidates. They never prove equivalence.
- **Code becomes protocol:** an admitted atom states what it requires, guarantees and can affect, and what evidence makes substitution safe. Unrecognized structure is recorded as typed residue, never guessed.
- **Parallel candidates, serial truth:** workers produce candidates and proofs. Only verified changes advance shared state, through serial admission and merge commits. No model or agent certifies its own output.
- **Verification order:** diff → linter → compile → tests → runtime. Results are recorded literally as PASS, FAIL, HOLD or NOT_RUN.
- **History decides:** inventory history and every PR state before changing an owner, preserve the additive superset, and restore lost code from exact history.

Existing license, provenance, custody and repository-specific rules stay in force. This pointer is a policy record, not evidence that any code has already been transformed or verified.

<!-- BEGIN SYNEXIA-LDD-INVARIANT-1 -->
## Owner invariant — LDD: Log-Driven Scaffolding Development (2026-12-24)

LDD is mandatory for new development, repair, atomization and patternization, in addition to existing M3/MOP, recipe-first, consolidation-first and acceptance rules. It applies to human and agent work. A chat prompt, TODO, issue or accepted FAQ is a work input, not evidence of an implemented contract.

1. **Establish the truth first.** Pin the source revision, prompt/TODO identity, scope, existing tests, contracts, callers/callees and known gaps. Document the business intent, interface, inputs/outputs, exceptions, effects, state/lifetime, cost and examples; mark unknowns, conflicts and assumptions explicitly. No invented behavior or automatic promotion of model output.
2. **Drill down progressively:** repository → project → module → package → file → class → function/method → imports, dependencies and atoms. Record each scope's owner, parent, requirements and source evidence. Resolve imports, symbol bindings, call boundaries and dependencies with the compiler/AST/LST, not text guesses. Scaffold from the top down in an isolated candidate/fixture; each unresolved body remains a conspicuous failing stub, never a fake successful production implementation.
3. **Log at each boundary, down and up.** All new scaffolds and changed method boundaries require structured entry/exit/failure evidence with stable scope/call/parent IDs, source revision, phase and outcome. Use the project's logging/tracing facility, bounded diagnostics and redaction; never log raw secrets, personal data or arbitrary argument/result payloads. Instrumentation must preserve semantics, performance budgets, exceptions, ordering and lifetime; no logging-induced behavior changes. Logs establish observed facts only; missing observations are UNKNOWN, not proof of correctness or absence.
4. **Make each unit self-sufficient within its contract:** document caller/callee obligations, inputs, outputs, pre/postconditions, effects, errors, dependency ownership, concurrency and examples; atomize cohesive internal logic and patternize repeated structures through qualified, reusable recipes. Preserve external signatures, public contract and behavior unless separately approved. Tests for reusable recipes and retained counterexamples are mandatory; no unresolved stubs in delivered production paths.
5. **Drill up and reconcile:** atom/method → class/file → package → module → project → repository (and consuming repositories). Keep linked documentation synchronized in both directions. Verify caller/callee and dependency closure and run diff, lint, compile, regression tests and runtime gates as applicable. Record PASS/FAIL/NOT_RUN independently; do not report an unrun gate as pass. No widening or promotion while a required child gate fails or is unrun; retain all failures and residuals.
6. **CPU-first evidence and refinement:** use the existing MOP/M3 orchestration, build-log signals and CPULLM extractive/hierarchical/Luhn summarizers where available, pinned to input/tool revisions. Keep byte/hash-indexed sources, diagnostics, coverage/residuals and append-only receipts. Summary and LLM results are candidates, never acceptance evidence on their own. Reuse exact-input receipts, refine recipes/tools from verified failures, and require deterministic replay/idempotence where applicable.
7. **Delivery:** keep scoped, additive changes and preserve existing instruction files and contracts. No force-push, rebase or squash of protected append-only development history. Reconcile with the canonical owner before publishing reusable recipes/tools; product repositories receive qualified outputs, not unverified donor code. If shared tools or gates are unavailable, record the limitation and keep work unqualified.

This invariant governs implementation and documentation; it does not supersede stricter safety, privacy, licensing, repository-specific constraints or required approval gates.
**LDD debugging and regression loop (2026-12-25).** Apply the same FLLDCIM/MOP/M3 traversal to bugs, enhancements, documentation, proposals, SDK glue and the development tools themselves. Begin with a pinned reproducible observation or a typed unresolved requirement. Record the expected outcome, actual outcome and failure fingerprint. Use the existing logger, debugger, test harness or build-log owner to place bounded, redacted diagnostic probes at the project, module, file, method and relevant atom boundaries. Follow actual callers, callees and dependencies and refine the smallest scope that distinguishes the same failure from success. Keep working behavior intact; stubs are only for missing behavior or isolated test doubles, and a reached unfinished stub fails explicitly. Retain the original failure and trace, compare the recipe-emitted candidate against the same stimulus and acceptance oracle, then re-run affected behavior, caller closure and parent gates bottom-up. Use existing MOP/M3 deterministic tools and extractive or hierarchical CPULLM summaries before sending typed residuals to a model. Debug text, assertions and summaries are observations, not independent verification. Preserve append-only receipts and counterexamples, record unobserved paths and unrun gates, and deposit authorized evidence in canonical Synexia, GitHub and Drive. Every nested agent instruction inherits this rule; repository-local stricter rules still apply.

**FAQ-Driven Development (M3-FAQDD).** Carry each work question as a stable, source-bound FAQ requirement with its answer or explicit unknown, observable acceptance and counterexamples, owning scope, dependencies, current test and evidence references. Reconcile the FAQ and documentation with execution facts from the same LDD traversal. Independent acceptance evidence is required at every affected boundary.

<!-- END SYNEXIA-LDD-INVARIANT-1 -->


<!-- M3-DCD-LDD-1:2026-12-26 -->
## M3-DCD-LDD-1 — mandatory all-module donor-first / debug-log development
All bugs, docs, proposals, enhancements, refactors, tests: pinned donor/license/API/fixture discovery before code; reuse > compose > bridge > adapt > fork > implement only typed gap. Apply M3/MOP, FAQDD, SYNEXIA-LDD, CPU-first knowledge compiler/Luhn/Sumy, bounded CpuLLM only for typed residual. Project->module->package->class->method->caller/callee/import drilldown, typed WHAT/HOW/WHY/IN/OUT/EFFECTS/COST/EXAMPLES stubs, safe structured debug logging (trace/span, contract hash, redacted shapes, branch, outcome, time), good/bad trace comparison and first-divergence bug isolation. Logs are evidence not semantic proof. Preserve stricter AGENTS, donor provenance, source/binary/behavior/security/privacy and independent bottom-up diff/lint/compile/tests/runtime gates; NOT_RUN != PASS. Small Maven-first plugins, OpenAPI only for established HTTP, recursive process refinement, source-pinned GitHub and Google Drive deposits; no archives or secrets.
<!-- /M3-DCD-LDD-1:2026-12-26 -->
