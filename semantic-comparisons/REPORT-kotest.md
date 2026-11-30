# Task graph and task input/output differences: kotest, baseline build (Gradle 9.9.2) vs Provider API branch build

| | Baseline build | Provider API branch build |
|---|---|---|
| Code | baseline commit `d285691bc` ("Upgrade Baseline Gradle") | migration branch tip `257cf363d` (`gradle-10-migration/20260618-0925-g951-to-PAPI-20260609`) |
| Gradle | `9.9.2` (release) | `10.0.0-20261126124457+0000` (built from the Provider API migration branch, revision `018f16a2641`) |
| JVM | Temurin 21.0.11 | Temurin 21.0.11 |
| Tasks in graph | 4,046 (root), 14 (`buildSrc`) | 4,046 (root), 14 (`buildSrc`) |
| Build result | passed | passed |

**The published BOM is broken on the Provider API branch build**, outside what `assemble` runs: unchanged `buildSrc` code builds each BOM coordinate with a string template over `MavenPublication.groupId`/`artifactId`/`version`, which are now `Property<String>`, so the generated `kotest-bom` POM has 1 dependency, `property 'groupId':property 'artifactId':property 'version'`, instead of 74 (`API-RECOMPILE`). No root-build input value differs, and every root-build product that differs at the same checkout path follows from the migration's own edits or the Gradle version string.

Both builds ran `clean assemble --no-scan --no-build-cache --no-configuration-cache -I skip-kotlin-metadata-check.init.gradle -I task-dump.init.gradle`, each with its distribution's `bin/gradle`; the metadata-check workaround is applied to both sides (whether it is still needed was not re-checked). `buildSrc/build` was deleted on both sides first, since `clean` does not reach `buildSrc`. The project makes `:assemble` depend on `:updateDaemonJvm`, which resolves toolchain download URLs over the network. Kotlin/Native, Kotlin/JS and Android tooling embed the absolute checkout path in their outputs, so the Provider API branch build was also run at the baseline's path (see "Same-path build").

## Summary

| Area | Result |
|---|---|
| Task graph | Same 4,046 tasks (root) and 14 (`buildSrc`), same types, same dependency edges, same planned order |
| Task outcomes | Same on every task except `:kotest-intellij-plugin:instrumentCode`: executed → skipped (`WORKAROUND`) |
| Differing tasks | 1,357 of 4,046 (root), 1,177 of them only because the checkout path differs (`CHECKOUT-PATH`); 7 of 14 (`buildSrc`); none added or removed |
| Build code changed by the migration | 2 files (+18/−9), see "Migrated build logic" |
| Task inputs | Root: no value differs; 4,031 values in 1,011 tasks were read through the eager-getter adapters. `buildSrc`: the core plugin list passed to the Kotlin DSL accessor generator (`CORE-PLUGINS`) and the implicit-imports compiler argument (`IMPLICIT-IMPORTS`) differ; 33 values in 3 tasks were read through the adapters |
| Compiled classes | Root: 4,075 of 4,327 class files identical. The others: 218 instrumented classes not produced (`WORKAROUND`), 34 classes of the edited `kotest-framework-plugin-gradle` module (`MIGRATED`). `buildSrc`: 6 classes compile differently from unchanged source (`API-RECOMPILE`), including the BOM template; the generated plugin accessors move to a differently named package (`CORE-PLUGINS`) |
| Kotlin libraries | 737 of 780 `.klib` files identical; the other 43 embed the checkout path and are identical at the same path (`CHECKOUT-PATH`) |
| Jars and AARs | 432 of 435 jars and all 3 AARs identical. `kotest-framework-plugin-gradle` jar and sources jar (`MIGRATED`); `kotest-intellij-plugin` base jar, only `MANIFEST.MF` (`GRADLE-VERSION`) |
| Other outputs | Kotlin `last-build.bin` of 84 tasks (`KT-STATE`); Android manifest-merger reports and resource state (`RUN-VARIANCE`); Android blame and path-map files (`GRADLE-VERSION`) |
| BOM (outside `assemble`) | **Broken**: `:kotest-bom:generatePomFileForKotestBomPublication` writes 1 bogus dependency instead of 74 |

## Migrated build logic

| Edit | Task | In the `assemble` graph? | Result |
|---|---|---|---|
| `KotestPlugin.kt` (`kotest-framework-plugin-gradle`): `includePatterns`/`commandLineIncludePatterns` read with `.get()`; `clear()` → `set(emptySet())`; `isFailOnNoMatchingTests`/`isIgnoreExitValue` → property assignment | compiled in `:kotest-framework:kotest-framework-plugin-gradle:compileKotlin` | compiled yes, run **no** | 34 classes, the jar and the sources jar differ. The plugin's code runs when a consuming build runs tests; not exercised. |
| `instrumentCode = true` → `false` (`kotest-intellij-plugin/build.gradle.kts`), because the IntelliJ Platform plugin's instrumentation failed on the ASM bundled in the targeted distribution | `:kotest-intellij-plugin:instrumentCode` | yes | Skipped; its 218 instrumented classes and `kotest-intellij-plugin.kotlin_module` are not produced. The base jar's 278 entries are identical except `MANIFEST.MF`. Whether instrumentation works with this branch build was **not checked**. |

## Basis

Mnemonics are defined in the [index](README.md#reason-mnemonics).

| Mnemonic | Basis |
|---|---|
| `API-RECOMPILE` | `buildSrc`, unchanged source, verified with `javap -c -p`. `Kotest_publishing_conventions_gradle$9$1$2$1$1`: `MavenPublication.getGroupId/ArtifactId/Version` return `Property`, and the string template concatenates the three `Property` objects (`makeConcatWithConstants(Property, Property, Property)`). Running `:kotest-bom:generatePomFileForKotestBomPublication` on both sides: 74 `<dependency>` entries in the baseline build's POM, 1 in the Provider API branch build's, with `<groupId>property 'groupId'</groupId>`; the task succeeds on both. The fix is `.get()` on each property. `Kotest_base_gradle$2` (`preserveFileTimestamps`/`reproducibleFileOrder` assigned through `assign`; jars identical), `Kotlin_conventions_gradle$2$1` (`failOnNoMatchingTests` through `assign`), `Kotlin_conventions_gradle$2`, `Kotest_jvm_conventions_gradle$5`, `Kotest_junit4_conventions_gradle$5` (`Test.getJvmArgumentProviders()` returns `ListProperty`): their runtime effect, outside `assemble`, was **not checked**. |
| `CORE-PLUGINS` | `buildSrc` `:generateExternalPluginSpecBuilders`: the input `pluginEntries` lists `org.gradle.groovy-gradle-plugin` in the baseline build only. Verified from the dumps. The generated `PluginSpecBuilders.kt` loses that accessor, and the accessor classes are generated into a package named by a hash of the list (`_b5a15ee…` vs `_9cba30f…`); verified with `javap -c -p`: 17 classes in each package, identical once the package name is normalized except `PluginSpecBuildersKt`, which lacks `getGroovy-gradle-plugin`. `Kotest_base_gradle`, `Kotest_publishing_conventions_gradle` and their plugins-block classes differ only in that package name. The plugin exists in both distributions (on the branch its implementation moved, commit "Move precompiled Groovy script plugins to dsl platform"); why it is not in the list was **not checked**. |
| `IMPLICIT-IMPORTS` | `buildSrc` `:compileKotlin`, `:compilePluginsBlocks`: `freeCompilerArgs` differ only in `-Xscript-resolver-environment=kotlinDslImplicitImports=…`. Verified from the dumps. |
| `MIGRATED` | `KotestPlugin.kt` is the only differing source input. `zipfile`: the module jar has the same 62 entries, 34 classes differ; the sources jar differs only in `KotestPlugin.kt`. Also the module's Kotlin incremental caches and classpath snapshot. |
| `WORKAROUND` | `:kotest-intellij-plugin:instrumentCode`: outcome, the 219 output files, and the `javaCompilerConfiguration` input (10 jars), which is not resolved when the task is skipped. Verified from the dumps. |
| `CHECKOUT-PATH` | 1,177 root tasks differ only in the two-worktree comparison and not at all when the Provider API branch build runs at the baseline's path: 558 `KotlinNativeCompile`, 279 `DefaultTask`, 202 `MetadataDependencyTransformationTask`, 86 `KspAATask`, 43 `Jar`, 6 `ExportKotlinProjectDataTask`, 3 `ProcessResources`; none by an input value. Their 865 differing output files: 386 `.json` files identical once the checkout path is normalized (verified on all 386); 433 `.knf` files that embed the checkout path in binary form; 43 `.klib` archives with the same entries, differing only in their `.knf` files and the `serializedIrFileFingerprints` of the manifest. The same applies to path-dependent files of 180 other tasks (Kotlin incremental caches, `compiledDirectory`). |
| `KT-STATE` | `last-build.bin` of 84 Kotlin compile tasks (43 `Kotlin2JsCompile`, 41 `KotlinCompile`). Differs on the same 84 tasks between two baseline runs. |
| `RUN-VARIANCE` | 3 Android manifest-merger reports, 3 `compile-file-map.properties` of `MergeResources`, and the output directories of 2 `ProcessResources` tasks. Differ between two baseline runs too. |
| `GRADLE-VERSION` | `:kotest-intellij-plugin:generateManifest` and the base jar: `Created-By: Gradle 9.9.2` vs `Created-By: Gradle 10.0.0-…` (`diff`; `zipfile`). Android `mergeReleaseResources` (131 blame files, `merger.xml`), `mapReleaseSourceSetPaths` (`file-map.txt`) and `verifyReleaseResources` (5 transformed AndroidX resource directories): paths under `caches/<Gradle version>/transforms/<hash>/`. Verified on `values.json`, `merger.xml` (17 such paths each side) and `file-map.txt` (42): the version and the transform hashes differ, and in `values.json` the entry order follows them. The other blame files were not individually checked. |
| `GRADLE-LIBS` | The Gradle API jars (`gradle-api`, `gradle-kotlin-dsl*`, installation beacon) on the classpaths of `kotest-framework-plugin-gradle` (`compileJava`, `javadoc`, the `compileKotlin` classpath snapshot) and of the `buildSrc` compile tasks. Verified by path. |
| `UPSTREAM` | 79 `*Classes` tasks whose input is a Kotlin compile task's `cacheable` directory (which contains `last-build.bin`); `buildSrc`: the accessor sources and compiled plugins blocks as inputs, the Kotlin incremental caches and classpath snapshots, `buildSrc.jar`. Verified by path. |

## Same-path build

Kotlin/Native, Kotlin/JS and Android outputs embed the absolute checkout path, and the two worktrees are at different paths. To separate that from the distribution, the Provider API branch build was run a second time with the two worktree directories swapped, so it ran at the baseline's path. Against the baseline build, 186 root tasks differ: the 180 classified above under every mnemonic except `CHECKOUT-PATH`, plus 6 whose state came from the swapped worktree's earlier build (`DISK-STATE`: 4 Android ProGuard merge tasks executed instead of up-to-date, and output differences of 2 `ProcessResources` tasks that differ between two baseline runs too). All 780 `.klib` files are then identical. In `buildSrc`, the same 7 tasks differ as in the two-worktree comparison.

## Task graph

No differences: same 4,046 root tasks and 14 `buildSrc` tasks, same types, same `dependsOn` edges, same planned order. Outcomes are the same except `:kotest-intellij-plugin:instrumentCode` (`WORKAROUND`).

## Differences, root build

Each row is one kind of difference; the count is the number of tasks showing it. A task can appear in more than one row.

| Task type | Difference | Tasks | Reason |
|---|---|---|---|
| `KotlinNativeCompile`, `DefaultTask`, `MetadataDependencyTransformationTask`, `KspAATask`, `Jar`, `ExportKotlinProjectDataTask`, `ProcessResources` | `.knf`, `.klib` and `.json` files, as outputs and as inputs of later tasks | 1,177 | `CHECKOUT-PATH` |
| Kotlin compile tasks | path-dependent incremental caches and `compiledDirectory` files | 180 of the others | `CHECKOUT-PATH` |
| `Kotlin2JsCompile`, `KotlinCompile` | output `last-build.bin` | 84 | `KT-STATE` |
| `DefaultTask` (`*Classes`) | input: the compile task's `cacheable` directory | 79 | `UPSTREAM` |
| `KotlinCompile`, `Jar` (`kotest-framework-plugin-gradle`) | source `KotestPlugin.kt`, 34 classes, incremental caches, jar, sources jar | 3 | `MIGRATED` |
| `JavaCompile`, `Javadoc`, `KotlinCompile` (`kotest-framework-plugin-gradle`) | Gradle API jars on the classpath | 3 | `GRADLE-LIBS` |
| `InstrumentCodeTask` | executed → skipped; 219 outputs; `javaCompilerConfiguration` | 1 | `WORKAROUND` |
| `GenerateManifestTask`, `Jar` (`kotest-intellij-plugin`) | `Created-By` in `MANIFEST.MF` | 2 | `GRADLE-VERSION` |
| `MergeResources`, `MapSourceSetPathsTask`, `VerifyLibraryResourcesTask` | paths under the version-specific cache directory | 3 | `GRADLE-VERSION` |
| `ProcessLibraryManifest`, `MergeResources`, `ProcessResources` | merger reports, `compile-file-map.properties`, resource directories | 8 | `RUN-VARIANCE` |

Union of the rows: 1,357 tasks.

## Differences, `buildSrc`

7 of the 14 tasks are identical (`:checkKotlinCompilerVersion`, `:checkKotlinGradlePluginConfigurationErrors`, `:classes`, `:extractPrecompiledScriptPluginPlugins`, `:generateScriptPluginAdapters`, `:pluginDescriptors`, `:processResources`).

| Task | Difference | Reason |
|---|---|---|
| `:generateExternalPluginSpecBuilders` | input `pluginEntries`; generated `PluginSpecBuilders.kt` and implicit-imports metadata | `CORE-PLUGINS` |
| `:compileKotlin`, `:compilePluginsBlocks` | input `PluginSpecBuilders.kt`; output: the accessor classes in a renamed package, the classes that reference it | `CORE-PLUGINS` |
| `:compileKotlin`, `:compilePluginsBlocks` | `freeCompilerArgs`: implicit imports | `IMPLICIT-IMPORTS` |
| `:compileKotlin` | 6 convention-plugin classes, including the BOM template | `API-RECOMPILE` |
| `:compileKotlin`, `:compilePluginsBlocks`, `:compileJava`, `:compileGroovy`, `:generatePrecompiledScriptPluginAccessors` | Gradle API jars on the classpaths | `GRADLE-LIBS` |
| `:generatePrecompiledScriptPluginAccessors`, `:compileKotlin`, `:compilePluginsBlocks`, `:jar` | compiled plugins blocks and accessor metadata as input; incremental caches, classpath snapshots; `buildSrc.jar` | `UPSTREAM` |
