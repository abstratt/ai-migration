# Semantic comparisons: baseline build vs Provider API branch build

Each comparison runs `clean assemble` twice on the same project:

- **Baseline build**: the baseline commit (the commit before "Swap Gradle Distribution" on the project's `gradle-10-migration/…` branch) on the Gradle 9.9.2 release.
- **Provider API branch build**: the migration branch tip on a distribution built from the Provider API migration branch. The "Branch build" column names it per project:
  - `018f16a`: Gradle `10.0.0-20261126124457+0000`, revision `018f16a2641`;
  - `8779a72`: Gradle `9.9.0-20261124151743+0000`, revision `8779a723` (an earlier build of the branch).

An init script dumps the task graph and every task's inputs and outputs in a form that does not depend on the Gradle version, and the two dumps are compared. Every difference is tagged with a reason mnemonic.

Input values are compared by **eager-API semantics**: where a lazy property replaced an eager one, the dump reads it through the generated eager-getter adapter (`<Type>_Adapter.access_get_<accessor>`), which is what code compiled against an earlier Gradle sees.

The tools and the procedure are in the `provider-api-build-comparison` skill (`.claude/skills/provider-api-build-comparison/`). Dumps, logs and raw comparison output are in `out/task-compare-g992/<project>/` (not committed).

## Reports

Ordered from the smallest migration to the largest (build code the migration changed).

| Project | Report | Migration changed build code? | Task graph | Differing tasks | Adapters | Branch build | Last run | Headline result |
|---|---|---|---|---|---|---|---|---|
| gradle-lint-plugin | [report](REPORT-gradle-lint-plugin.md) | No | 19 tasks, identical | 12 of 19 | yes | `018f16a` | 2026-11-26 15:46 | No input value differs. Compiled classes identical; jars differ only in build date, Gradle version and commit hash |
| micronaut-core | [report](REPORT-micronaut-core.md) | No | 741 tasks, identical; `buildSrc` 9, identical | 32 of 741 | yes | `018f16a` | 2026-11-26 18:11 | No input value differs. All classes and jars identical. Java incremental-compilation state written in a different order on 27 modules |
| detekt | [report](REPORT-detekt.md) | Yes, 2 edits in 1 build script | Root 322, `build-logic` 13, `detekt-gradle-plugin` 8: all identical | 39 of 322 (root) | yes | `018f16a` | 2026-11-30 09:45 | One eager getter returns a different value: `JavaExec.defaultCharacterEncoding` `UTF-8` → `null` (`EAGER-DEFAULT`). All root classes and jars identical; start scripts link to a different Gradle commit. In `build-logic`, a precompiled script plugin compiles to different bytecode because assigned properties changed type, and the generated plugin accessors lack `groovy-gradle-plugin` (`CORE-PLUGINS`) |
| hibernate-orm | [report](REPORT-hibernate-orm.md) | Yes, 4 files (+12/−11), 2 of them in `local-build-plugins` | 307 tasks, identical; `local-build-plugins` 11, identical | 13 of 307 | yes | `018f16a` | 2026-11-27 01:21 | No input value or build product differs because of the distribution. The Maven plugin descriptor lists one dependency with an empty `<type>`, from a race between parallel tasks that a second baseline run reproduces (`TASK-RACE`); all classes identical |
| spring-framework | [report](REPORT-spring-framework.md) | Yes, 6 files (+16/−62): `spring-aspects` excluded from the build, one `+=` rewritten | Root 197 → 190 (the 7 `spring-aspects` tasks removed); `buildSrc` 16, identical | 21 of 190, −7 removed | yes | `018f16a` | 2026-11-27 10:58 | The migration drops `spring-aspects` (AspectJ plugin incompatible with the targeted distribution). Otherwise no root input value or build product differs because of the distribution. In `buildSrc`, `Test.defaultCharacterEncoding` `UTF-8` → `null` (`EAGER-DEFAULT`) |
| groovy | [report](REPORT-groovy.md) | Yes, 7 files (+13/−12), 5 of them in `build-logic` | 497 tasks, identical; `build-logic` 9, identical | 74 of 497 | yes | `8779a72` | 2026-11-25 17:57 | The migration's own edit makes javadoc receive three `-tag` options instead of one (the original code overwrote them); Javadoc HTML identical. No build-product difference attributable to the distribution; one class varies in method order between runs. In `build-logic`, the branch's Groovy DSL compiler wraps `+=` in unedited script code |
| kotest | [report](REPORT-kotest.md) | Yes, 2 files (+18/−9), including the project's Gradle plugin | 4,046 tasks, identical; `buildSrc` 14, identical | 1,357 of 4,046 (1,177 only because the checkout path differs) | yes | `018f16a` | 2026-11-27 11:44 | **Published BOM broken**: unchanged `buildSrc` code builds BOM coordinates with a string template over `MavenPublication` properties, which interpolates `Property` objects (outside `assemble`). No root input value differs; at the same checkout path, every differing build product follows from the migration's edits or the Gradle version |
| kafka | [report](REPORT-kafka.md) | Yes, about 15 edits in the root `build.gradle` (+16/−15) | 456 tasks, identical | 125 of 456 | yes | `8779a72` | 2026-11-25 18:08 | One eager getter returns a different value: `JavaExec.defaultCharacterEncoding` `UTF-8` → `null` (`EAGER-DEFAULT`), no visible effect. Migrated compiler-argument code yields identical arguments; all 7,987 classes identical; jars differ only in entry timestamps |

A task differs when anything recorded for it differs: an input value, an input or output file, its outcome, or the text of a property it could not read. Most differing tasks have no build-product difference; each report classifies every one.

Times are local (UTC−3), when the Provider API branch build's dump was written.

## Reason mnemonics

Every difference in a report is tagged with one of these. Each report's "Basis" table gives the project-specific evidence for the ones it uses.

| Mnemonic | Kind | Meaning |
|---|---|---|
| `API-ADDED` | Task API | The task type declares an input property that it does not declare in the baseline build. |
| `API-RENAME` | Task API | An input property of a Gradle task type has a different name in the two builds; its value is the same. |
| `API-DECLARATION` | Task API | The task type declares its inputs differently: an input property removed, or a file input normalized differently. |
| `API-RECOMPILE` | Compilation | Unchanged build source compiles to different bytecode because a Gradle API it uses changed, e.g. an assigned property changed type. |
| `BUILD-METADATA` | Outputs | A generated manifest or properties file embeds the build date or the Gradle version. |
| `BUILD-TIME` | Outputs | An archive differs only in the timestamps of its entries, which record when each build ran. |
| `CHECKOUT-PATH` | Comparison setup | A generated file embeds the absolute path of the checkout, and the two builds ran in different directories. |
| `COMPILE-ORDER` | Outputs | Incremental-compilation state (`previous-compilation-data.bin`) holds the same values in a different order, and is identical between two runs of the baseline build, so the order follows the distribution. Not a build product. |
| `COMPILE-STATE` | Outputs | Incremental-compilation state (`previous-compilation-data.bin`) differs. Not a build product. |
| `CORE-PLUGINS` | Environment | The list of core plugins passed to the Kotlin DSL accessor generator differs between the two distributions, so the generated accessors and the package they are generated into differ. |
| `DERIVED-CP` | Environment | Data computed from a classpath (e.g. Kotlin classpath snapshots) differs because the classpath differs. |
| `DISK-STATE` | Comparison setup | A task outcome or a configuration-time value depends on what was on disk before the build, not on the Gradle version. |
| `DSL-TRANSFORM` | Outputs | The branch's Groovy DSL compiler rewrites compound assignments `a += b` into `forCompoundAssignment(a) + b` wrapped in `toAssignmentResult(…)`, to support `+=` on lazy properties; 9.9.2 has no such transform. |
| `EAGER-DEFAULT` | Task API | The old eager getter returned a computed default when nothing was set; read through the adapter, the branch's getter returns `null` because the lazy property is unset. A real change in the eager API. |
| `EXEC-MUTATION` | Task API | A task action modifies its own input, so a value read after execution differs from the value the task started with. |
| `GEN-NAME` | Project non-determinism | A compiler gives a synthetic element a generated name that varies between runs; everything else is identical. |
| `GEN-ORDER` | Project non-determinism | A compiler or annotation processor emits the same elements (methods, constants) in an order that varies between runs; everything else is identical. |
| `GIT-REV` | Comparison setup | The build records the commit hash, and the two builds ran from different commits. |
| `GRADLE-LIBS` | Environment | A classpath contains files of the Gradle distribution itself: generated `gradle-api` / `gradle-test-kit` jars, the installation beacon, embedded Kotlin. |
| `GRADLE-VERSION` | Outputs | A file or input contains the Gradle version or the Gradle commit it was built from, or a path under the version-specific Gradle cache directory. |
| `IMPLICIT-IMPORTS` | Environment | The `kotlin-dsl` compiler argument that lists the implicit imports has different content, because the two distributions' public APIs differ. |
| `KT-STATE` | Outputs | Kotlin incremental-compilation state (`last-build.bin`, lookup tables, shrunk classpath snapshot) differs. Not a build product. |
| `MIGRATED` | Build logic | The difference follows from a source change made by the migration. |
| `QUERY-ERROR` | Tool noise | The dump script could not read a property; only the error text differs, or the property appears on one side only. The property is not compared. |
| `RUN-VARIANCE` | Outputs | Differs between two runs of the same build at the same path, e.g. test reports that record timestamps and durations. |
| `TASK-RACE` | Project non-determinism | A task reads another task's output without depending on that task; with parallel execution, whether the output exists when the task runs varies between runs. |
| `TOSTRING` | Tool noise | The value is an object without a stable string form; only its `toString()` text differs. |
| `UPSTREAM` | Propagation | The file differs only because it is, or contains, the output of another task that already differs. |
| `VALUE-UNSET` | Task API | A lazy property read directly, not through the adapter, shows `null` where the eager getter returned a default. |
| `VERSION-STRING` | Outputs | A generated file embeds the Gradle version. |
| `WORKAROUND` | Build logic | Consequence of a workaround the migration applied on the branch. |

## Differences tied to the Gradle distribution

| Difference | Task type | Projects |
|---|---|---|
| eager getter `getDefaultCharacterEncoding()` returns `null` instead of the default charset when unset (`EAGER-DEFAULT`) | `JavaExec`, `Test` | detekt, kafka, spring-framework (`buildSrc`) |
| BOM coordinates built by string template over `MavenPublication.groupId`/`artifactId`/`version` interpolate `Property` objects | `buildSrc` convention plugin | kotest |
| input `selectedConfiguration` only in the Provider API branch build | `DependencyReportTask` | gradle-lint-plugin |
| `Test.testFrameworkProperty` input named `testFramework` (`API-RENAME`); `PluginUnderTestMetadata` drops its `paths` input and fingerprints the plugin classpath by absolute path (`API-DECLARATION`); same output | `Test`, `PluginUnderTestMetadata` | spring-framework (`buildSrc`) |
| `jacoco.toolVersion = …` and `Test` / test-logging assignments compile to `get…(): Property` plus assignment instead of the setters (`API-RECOMPILE`) | precompiled Kotlin script plugin | detekt (`build-logic`) |
| eager `options.getJFlags()` read after execution: 9.9.2 leaks the execution-time `-Xmx<maxMemory>` into the task's own options (shared list in the options copy); the branch does not. Both start javadoc with the same `-J-Xmx…` (`EXEC-MUTATION`) | `Javadoc` | groovy |
| compound assignments `a += b` in Groovy DSL scripts compile to `forCompoundAssignment(a) + b` wrapped in `toAssignmentResult(…)` (`DSL-TRANSFORM`) | precompiled Groovy script plugin | groovy (`build-logic`), hibernate-orm (`local-build-plugins`) |
| classpaths contain jars of the Gradle distribution itself (`gradle-api`, installation beacon) | compile tasks of plugin builds | gradle-lint-plugin, micronaut-core (`buildSrc`), detekt (`build-logic`), kotest (`buildSrc`), groovy (`build-logic`), hibernate-orm (`local-build-plugins` and the `hibernate-gradle-plugin` project), spring-framework (`buildSrc`) |
| generated or compiled files that follow the distribution: adapter sources embedding the Gradle version; the implicit-imports compiler argument of `kotlin-dsl`; Checkstyle HTML reports naming the Gradle version; Kotlin DSL plugin accessors generated from the distribution's core plugin list (`CORE-PLUGINS`); `Created-By` manifests and Android files with paths under the version-specific cache directory (`GRADLE-VERSION`) | `buildSrc` / `build-logic` tasks | micronaut-core (`buildSrc`), detekt (`build-logic`: `CORE-PLUGINS`), groovy (`build-logic`), hibernate-orm (`local-build-plugins`), spring-framework (`buildSrc`), kotest (`buildSrc`, Android, IntelliJ plugin manifest) |
| start scripts link to `unixStartScript.txt` at the Gradle commit the distribution was built from (`CreateStartScripts.gitRef`, `GRADLE-VERSION`) | `CreateStartScripts` | detekt |
| `previous-compilation-data.bin` differs, and is identical between two baseline runs. In micronaut-core: the same 32-bit values in a different order (`COMPILE-ORDER`); in groovy, content not inspected | `JavaCompile`, `GroovyCompile` | micronaut-core (27 tasks), groovy (9 tasks) |

## Differences not tied to the Gradle distribution

| Difference | Basis | Projects |
|---|---|---|
| Kotlin `last-build.bin` | Holds only the time of the build; differs between two runs of the baseline build (control runs in detekt, micronaut-core, spring-framework and kotest). | gradle-lint-plugin, micronaut-core, detekt, kotest, spring-framework |
| Java `previous-compilation-data.bin` | Control runs: differs between two baseline runs on 1 task in kafka, on 18 in hibernate-orm, on 20 in spring-framework. | kafka, hibernate-orm, spring-framework |
| Maven plugin descriptor lists a project dependency with an empty `<type>` (`TASK-RACE`: the descriptor task reads the dependency's jar without depending on the jar task) | Control run: the second baseline run has the Provider API branch build's descriptor. | hibernate-orm |
| Task outcomes that depend on what was on disk before the build (`DISK-STATE`) | In detekt: outputs outside `build/`, and task history kept per Gradle version, so up-to-date in both baseline runs and executed in the Provider API branch build. In kotest, only in the same-path build. | detekt, kotest |
| Android manifest-merger reports and resource state (`RUN-VARIANCE`) | Differ between two runs of the baseline build. | kotest |
| Javadoc `-tag` options: one in the baseline build, three after the migration (`MIGRATED`: the original code's repeated `addStringOption('tag', …)` calls overwrote each other) | Read from `javadoc.options` on both sides; no source uses the tags, Javadoc output identical. | groovy |
| A module removed from the build by the migration, with the code that needs it (`WORKAROUND`: the AspectJ plugin was incompatible with the targeted distribution) | Removed tasks, classpath entries and classes match the edits. | spring-framework (`spring-aspects`) |
| Name of a synthetic local variable in a javac-compiled class (`GEN-NAME`) | Differs between two runs of the baseline build. | spring-framework |
| Test reports and results (timestamps, durations; `RUN-VARIANCE`) | Differ between two runs of the baseline build. | spring-framework (`buildSrc`) |
| Order of two synthetic methods in a Groovy-compiled class | Groovy compiler non-determinism; differs between two runs of the baseline build. | groovy |
| Jar entry timestamps | The project preserves file timestamps; entries and content are equal. | kafka |
| Build date and commit hash in manifests | The two builds ran at different times from different commits. | gradle-lint-plugin |
| Absolute checkout path in generated files | The two builds ran in different directories. | detekt, kotest (1,177 tasks: Kotlin/Native and Kotlin/JS `.knf`, `.klib`, `.json` files), hibernate-orm (29 ANTLR-generated sources), spring-framework (`buildSrc` Checkstyle XML reports, plugin-under-test metadata) |
| Tool noise: `toString()` text of `Javadoc` options; property query errors ("resolution without an exclusive lock") | Limitations of the dump script. | gradle-lint-plugin, groovy, kafka |

## Caveats that apply to all reports

- The Provider API branch build identifies itself as 10.0.0 (`018f16a`) or 9.9.0 (`8779a72`) and the baseline build is 9.9.2, so the two also differ by mainline changes outside the Provider API branch (on `8779a72`, for example, embedded Kotlin 2.4.20 vs 2.4.21). The reports do not separate these from Provider API changes.
- Only tasks reached by `assemble` are covered: no tests and no verification tasks.
- File collections are compared as sets, so a reordered classpath shows as identical.
- Properties the dump script cannot read are not compared.
- Reason mnemonics were assigned per project and checked by hand; the compare script does not produce them.

## Appendix: how the comparison is implemented

The scripts are in `.claude/skills/provider-api-build-comparison/scripts/`; the skill's `SKILL.md` has the step-by-step procedure and `references/tool-README.md` the dump format.

### Builds

- **Checkouts.** The project's fork is cloned once. Two detached worktrees are created from it: one at the baseline commit and one at the migration branch tip. The two builds therefore run in different directories, which is why `CHECKOUT-PATH` exists.
- **Distributions.** Each side runs its distribution's `bin/gradle` directly, never the project's wrapper: the Gradle 9.9.2 release for the baseline build, the distribution built from the Provider API branch for the other.
- **Command line.** Both sides run the same command:

  ```sh
  gradle clean assemble --no-scan --no-build-cache --no-configuration-cache \
      -I task-dump.init.gradle -Dtaskdump.out=<dump file> [workaround init scripts or -P flags, the same on both sides]
  ```

  - `clean` and `--no-build-cache` make every task run, so every output comes from the build being measured.
  - `--no-configuration-cache` is needed because the init script uses task-graph listeners.
  - `clean` does not reach `buildSrc` or included builds, so their `build` directories are deleted before each run.
- **Daemons and JDK.** Daemons of both distributions are stopped before each run. Both sides use the same JDK.

### The dump (`task-dump.init.gradle`)

The init script writes one JSON file per build: the root build's file, plus one next to it for `buildSrc` and for each included build. Each file holds the requested tasks, the planned execution order, and one record per task in the graph. A record has:

- the task's type, outcome and direct `dependsOn` edges;
- **input values and input files**, read in `taskGraph.beforeTask`, right before the task's actions run (when Gradle fingerprints them);
- **output files**, read in `taskGraph.afterTask`, right after the task finishes.

How the properties are read:

- **Property walk.** Properties are enumerated with Gradle's internal `PropertyWalker` (via `TaskPropertyUtils.visitProperties`), the same walk Gradle uses to fingerprint a task. Every declared input and output is covered, including nested ones (`options.encoding`, `rootSpec$1.destPath`).
- **Eager-getter adapters.** For each input value, the script looks for a lazy getter annotated `@ReplacesEagerProperty` on the owning bean's class hierarchy. If it finds one, it calls the generated static accessor instead of reading the lazy property. That accessor is `org.gradle.internal.classpath.generated.<Type>_Adapter.access_get_<old getter>`, or the `$$BridgeFor$$` class of a custom adapter, and it is what code compiled against an earlier Gradle calls. The names of the values read this way are recorded (`inputPropertiesViaAdapter`) but not compared; they give the "read through adapters" counts in the reports. The 9.9.2 distribution has no such accessors, so its values are read directly.
- **Nested beans.** A `@Nested` bean is recorded as `{"implementation": "<class>"}`, the type Gradle fingerprints, and its properties separately as `<bean>.<property>`.
- **Normalization.** Values and paths are normalized so that the two builds line up:
  - absolute prefixes become `<root>`, `<gradle-home>`, `<gradle-user-home>` and `<home>`;
  - the Gradle version becomes `<gradle-version>`, and artifact-transform hashes become `/transforms/<hash>/`;
  - identity hashes, lambda class names and Gradle's `_Decorated` suffix are removed from `toString()` text.
- **Files.** Each file's raw content is hashed with SHA-256 (16 hex digits kept). An input directory gets one tree hash; an output directory is expanded into one entry per file. No classpath normalization is applied, so a jar Gradle would consider ABI-equal can still show as different.
- **Errors.** A property that cannot be read is recorded as an error text instead of a value.

### Comparison (`compare_dumps.py`)

For each pair of dumps (root, `buildSrc`, each included build), the script reports:

- tasks added and removed, and whether the common tasks run in the same order;
- for each common task, any difference in:
  - outcome or `dependsOn` edges;
  - an input value (lists element by element, long strings at the first differing character);
  - the files of an input or output property (removed, added, content changed);
  - the property-error texts.

File collections are compared as sets. A task with any difference counts as differing; that count is the "Differing tasks" column above.

### Classification (`classify_diffs.py`) and control runs

- **Grouping.** `classify_diffs.py` groups the differences by kind (task type, property, changed file names) and counts the tasks in each group, which is the basis of the difference tables in the reports. It also lists values that differ even though they were read through an adapter: these are real changes in what the eager getter returns (`EAGER-DEFAULT`).
- **Control run.** The baseline build is run a second time, the same way. Given that dump as well, the script reports what differs between the two baseline runs and between the second baseline run and the Provider API branch build. Whatever differs between two baseline runs is not caused by the distribution (`KT-STATE`, `COMPILE-STATE`, `RUN-VARIANCE`, `GEN-NAME`, `TASK-RACE`, `DISK-STATE`).
- **Same-path run.** When outputs embed the checkout path, the Provider API branch build is also run at the baseline worktree's path, with the two worktree directories swapped for the duration. This separates path-dependent outputs from distribution-dependent ones.

### Attribution and verification

Reason mnemonics are assigned by hand, not by the scripts. Before a difference is attributed, the build outputs themselves are inspected on both sides:

- class files with `javap -c -p` (code) and `javap -v` (constant pool and metadata);
- generated sources and other text with `diff`;
- jars and other archives with Python's `zipfile` (entry names, order, sizes and CRCs);
- eager-getter behaviour in the Gradle source of both versions.

Whatever was not verified this way is marked "not checked" in the report's Basis table.
