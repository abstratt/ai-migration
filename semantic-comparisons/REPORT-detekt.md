# Task graph and task input/output differences: detekt, baseline build (Gradle 9.9.2) vs Provider API branch build

| | Baseline build | Provider API branch build |
|---|---|---|
| Code | baseline commit `461748b90` ("Update actions/setup-java digest to ad2b381 (#9417)"; the branch has no "Upgrade Baseline Gradle" commit) | migration branch tip `79cced83a` (`gradle-10-migration/20260620-0232-g951-to-PAPI-20260609`) |
| Gradle | `9.9.2` (release) | `10.0.0-20261126124457+0000` (built from the Provider API migration branch, revision `018f16a2641`) |
| JVM | Temurin 21.0.11 | Temurin 21.0.11 |
| Tasks in graph | 322 (root), 13 (`build-logic`), 8 (`detekt-gradle-plugin`) | 322 (root), 13 (`build-logic`), 8 (`detekt-gradle-plugin`) |
| Build result | passed | passed |

One eager getter returns a different value: `JavaExec.defaultCharacterEncoding` reads `UTF-8` in the baseline build and `null` through the adapter in the Provider API branch build (`EAGER-DEFAULT`); every root class and jar is identical.

Both builds ran `clean assemble --no-scan --no-build-cache --no-configuration-cache -I task-dump.init.gradle`, each with its distribution's `bin/gradle`. No workaround was needed. detekt includes two builds, `build-logic` and `detekt-gradle-plugin`; `clean` does not reach them, so their `build` directories were deleted before each run and their tasks executed on both sides. The two `JavaExec` tasks of `:detekt-generator` write into `website/`, outside `build/`, so `clean` leaves their outputs in place.

## Summary

| Area | Result |
|---|---|
| Task graph | Same tasks, types, `dependsOn` edges and planned order in all three builds |
| Task outcomes | Same, except 2 `JavaExec` tasks: up-to-date in the baseline build, executed in the Provider API branch build (`DISK-STATE`) |
| Differing tasks | 39 of 322 (root), 6 of 13 (`build-logic`), 1 of 8 (`detekt-gradle-plugin`); none added or removed |
| Build code changed by the migration | 1 file, 2 edits; see "Migrated build logic" |
| Task inputs | One value differs when read through the adapter: `JavaExec.defaultCharacterEncoding` on 2 tasks (`EAGER-DEFAULT`). One other root value differs: the Gradle commit in `CreateStartScripts.gitRef` (`GRADLE-VERSION`). 836 values in 154 root tasks, 15 in 2 `build-logic` tasks and 15 in 2 `detekt-gradle-plugin` tasks were read through the eager-getter adapters |
| Compiled classes | All 1,520 root class files and all 184 `detekt-gradle-plugin` class files identical. In `build-logic`: 3 classes of the precompiled script plugin `module.gradle.kts` (`API-RECOMPILE`), and the 13 generated plugin-accessor classes, in a differently named package (`CORE-PLUGINS`) |
| Jars | All 70 root jars and the `detekt-gradle-plugin` jar identical. `build-logic.jar` contains the differing classes (`UPSTREAM`) |
| Other outputs | `detekt-generator` start script and the zip and tar distributions containing it (`GRADLE-VERSION`, `UPSTREAM`); `website/docs/gettingstarted/_cli-options.md` (`CHECKOUT-PATH`); Kotlin incremental-compilation state (`KT-STATE`) |

## Migrated build logic

| Edit | Task | In the `assemble` graph? | Result |
|---|---|---|---|
| `standardOutput as ByteArrayOutputStream` → `standardOutput.get() as …` (`detekt-generator/build.gradle.kts`) | `:detekt-generator:generateCliOptions` (`JavaExec`) | yes | Same dependencies and the same inputs apart from `defaultCharacterEncoding` (`EAGER-DEFAULT`). The output `_cli-options.md` differs only in the checkout path (`CHECKOUT-PATH`), so the `doLast` block that reads `standardOutput` wrote the same content. |
| `commandLine = listOf(…)` → `commandLine(…)` (`detekt-generator/build.gradle.kts`) | `:detekt-generator:verifyGeneratorOutput` (`Exec`) | **no** | Not exercised. |

## Basis

Mnemonics are defined in the [index](README.md#reason-mnemonics).

| Mnemonic | Basis |
|---|---|
| `EAGER-DEFAULT` | `:detekt-generator:generateCliOptions` and `:detekt-generator:generateDocumentation`, read through `JavaExec_Adapter`. Verified in the source: in 9.9.2, `JvmOptions.getDefaultCharacterEncoding()` returns the stored `file.encoding` entry, which the constructor sets to `Charset.defaultCharset()`. On the branch, `JavaForkOptions.getDefaultCharacterEncoding()` is a `@ReplacesEagerProperty Property<String>`, and detekt does not set it. The branch's `JvmOptions` still sets `file.encoding` to the default charset, so the forked JVM gets the same encoding (read from the code; the JVM's arguments were **not checked** at runtime). The output of `generateCliOptions` is identical apart from `CHECKOUT-PATH`; `generateDocumentation`'s outputs were **not checked**. |
| `GRADLE-VERSION` | `CreateStartScripts.gitRef` on `:detekt-cli:startScripts` and `:detekt-generator:startScripts`: `3d91ce3b8ca` (an ancestor of `v9.9.2`) vs `66832f7d09b` (an ancestor of `018f16a2641`). Verified with `diff`: the generated Unix start scripts differ only in line 60, the link to Gradle's `unixStartScript.txt` at that commit. |
| `UPSTREAM` | Root: the start script as input of `distZip` and `distTar` of `:detekt-cli` (skipped on both sides) and `:detekt-generator`. The `detekt-generator` zip: same 26 entries, only `bin/detekt-generator` differs in CRC (checked with `zipfile`); the tar differs the same way (not opened). `build-logic`: the generated accessor source as input of `:compileKotlin` and `:compilePluginsBlocks`, the compiled plugin blocks and accessor metadata as inputs, `build-logic.kotlin_module`, `build-logic.jar` (same 614 entries; the only differing entries are the 3 `API-RECOMPILE` classes, the 13 accessor classes and the module file). |
| `CHECKOUT-PATH` | `website/docs/gettingstarted/_cli-options.md`. Verified with `diff`: only the two "Default:" lines differ, and they name the `before` or `after` checkout. |
| `DISK-STATE` | The 2 `JavaExec` tasks: up-to-date in both baseline runs, executed in the Provider API branch build. Their outputs are outside `build/` and survive `clean`; task history is stored per Gradle version in the checkout's `.gradle/<version>/`, and the Provider API branch build had no history for its version. The control run has the same outcomes as the first baseline run. |
| `KT-STATE` | `last-build.bin` of 31 root `KotlinCompile` tasks and of `detekt-gradle-plugin` `:compileKotlin`: differs between two baseline runs too. `build-logic`: lookup tables and other files under `build/kotlin/` and `shrunk-classpath-snapshot.bin` of `:compileKotlin` and `:compilePluginsBlocks`, identical between two baseline runs apart from `last-build.bin`; they belong to the two tasks whose sources and classes differ, and their content was **not inspected**. |
| `CORE-PLUGINS` | `build-logic` `:generateExternalPluginSpecBuilders`: the input `pluginEntries` lacks `(org.gradle.groovy-gradle-plugin, …PrecompiledGroovyPluginsPlugin)` on the branch; no other entry differs. The generated `PluginSpecBuilders.kt` moves from package `gradle.kotlin.dsl.plugins._a3e00cd…` to `_29bb26d…`; with the package name normalized, `diff` shows only the missing `` `groovy-gradle-plugin` `` accessor. The `kotlin-dsl` implicit-imports argument of `:compileKotlin` and `:compilePluginsBlocks` differs only in that package name. Of the 13 accessor classes (in `build/classes/kotlin/main` and in the compiled plugin blocks), with the package name normalized, `javap -c -p -v` shows: 8 identical; `PluginSpecBuildersKt` without the `getGroovy-gradle-plugin` method; 4 `OrgJetbrains*PluginGroup` classes differing only in line numbers. The accessor metadata files of `:generatePrecompiledScriptPluginAccessors` have different hash-based names and the same content with the package name normalized. detekt's scripts do not use the missing accessor. |
| `API-RECOMPILE` | `build-logic` `module.gradle.kts`, unchanged by the migration. Verified with `javap -c -p`: `Module_gradle` calls `JacocoPluginExtension.getToolVersion(): Property` and assigns (was `setToolVersion(String)`); `Module_gradle$2` and `Module_gradle$2$1` configure `Test` tasks and test logging and differ in the same way: `Test.setMaxParallelForks(int)` and the `TestLoggingContainer` setters (`setEvents`, `setExceptionFormat`, `setShowExceptions`, …) become `Test.getMaxParallelForks()`, `getMaxHeapSize()` and `TestLoggingContainer.getEvents(): SetProperty`, `getExceptionFormat(): Property`, … followed by assignment. The `Test` tasks are not in the `assemble` graph; their runtime configuration was **not checked**. |
| `GRADLE-LIBS` | `build-logic`: `gradle-api`, `gradle-kotlin-dsl*` and installation-beacon jars on the classpaths of `:compileJava`, `:compileKotlin`, `:compilePluginsBlocks` and `:generatePrecompiledScriptPluginAccessors`. Verified by path. |
| `DERIVED-CP` | `build-logic`: Kotlin classpath snapshots of those jars, input of `:compileKotlin` and `:compilePluginsBlocks`. Verified by path (file names carry the Gradle version). |

## Task graph

No differences in any of the three builds: same tasks, same types, same `dependsOn` edges, same planned order.

## Differences, root build

Each row is one kind of difference; the count is the number of tasks showing it.

| Task type | Difference | Tasks | Reason |
|---|---|---|---|
| `JavaExec` | input `defaultCharacterEncoding`: `UTF-8` → `null` (read through `JavaExec_Adapter`) | 2: `:detekt-generator:generateCliOptions`, `:detekt-generator:generateDocumentation` | `EAGER-DEFAULT` |
| `JavaExec` | outcome up-to-date → executed | the same 2 | `DISK-STATE` |
| `JavaExec` | output `_cli-options.md` | 1 | `CHECKOUT-PATH` |
| `CreateStartScripts` | input `gitRef`; output Unix start script | 2 | `GRADLE-VERSION` |
| `Zip`, `Tar` | input start script; output archive (`detekt-generator` only; the `detekt-cli` tasks are skipped) | 4 | `UPSTREAM` |
| `KotlinCompile` | output `last-build.bin` | 31 | `KT-STATE` |

Union of the rows: 39 tasks.

## Differences, `build-logic`

7 of the 13 tasks are identical.

| Task | Difference | Reason |
|---|---|---|
| `:generateExternalPluginSpecBuilders` | input `pluginEntries`; outputs `PluginSpecBuilders.kt` and implicit-imports metadata | `CORE-PLUGINS` |
| `:compileKotlin`, `:compilePluginsBlocks` | input `compilerOptions.freeCompilerArgs` (accessor package name); output: the 13 accessor classes | `CORE-PLUGINS` |
| `:compileKotlin`, `:compilePluginsBlocks` | input `PluginSpecBuilders.kt`; `:compileKotlin` input `accessorsMetadata`; output `build-logic.kotlin_module` | `UPSTREAM` |
| `:compileKotlin` | output `Module_gradle`, `Module_gradle$2`, `Module_gradle$2$1` | `API-RECOMPILE` |
| `:compileKotlin`, `:compilePluginsBlocks` | outputs under `build/kotlin/` | `KT-STATE` |
| `:compileKotlin`, `:compilePluginsBlocks` | input `classpathSnapshot` | `DERIVED-CP` |
| `:compileJava`, `:compileKotlin`, `:generatePrecompiledScriptPluginAccessors` | input classpaths | `GRADLE-LIBS` |
| `:generatePrecompiledScriptPluginAccessors` | input `compiledPluginsBlocksDir` | `UPSTREAM` |
| `:generatePrecompiledScriptPluginAccessors` | output accessor metadata (file names) | `CORE-PLUGINS` |
| `:jar` | input: the differing classes; output `build-logic.jar` | `UPSTREAM` |

## Differences, `detekt-gradle-plugin`

| Task | Difference | Reason |
|---|---|---|
| `:compileKotlin` | output `last-build.bin` | `KT-STATE` |
