# Task graph and task input/output differences: groovy, baseline build (Gradle 9.9.2) vs Provider API branch build

| | Baseline build | Provider API branch build |
|---|---|---|
| Code | baseline commit `939b2f8db` ("Merge pull request #2 from apache/master"; the project was already on the baseline Gradle version, so the branch has no "Upgrade Baseline Gradle" commit) | migration branch tip `2b19530db` (`gradle-10-migration/20260615-1919-g951-to-PAPI-20260609`) |
| Gradle | `9.9.2` (release) | `10.0.0-20261126124457+0000` (built from the Provider API migration branch, revision `018f16a2641`) |
| JVM | Temurin 21.0.11 | Temurin 21.0.11 |
| Tasks in graph | 497 (root), 9 (`build-logic`) | 497 (root), 9 (`build-logic`) |
| Build result | passed | passed |

The only input value that differs is the one the migration changed on purpose: every `Javadoc` task passes three `-tag` options instead of one (`MIGRATED`), and the generated Javadoc is identical. No build product differs because of the distribution; Groovy and Java incremental-compilation state differs on 37 modules, and the project packages one of those files into its bootstrap jar.

Both builds ran `clean assemble --no-scan --no-build-cache --no-configuration-cache -I task-dump.init.gradle`, each with its distribution's `bin/gradle`. No workaround was needed. groovy has one included build, `build-logic`; its `build` directory was deleted on both sides first, since `clean` does not reach included builds.

## Summary

| Area | Result |
|---|---|
| Task graph | Same 497 tasks (root) and 9 (`build-logic`), same types, same dependency edges, same planned order |
| Task outcomes | Same on every task (root: 414 executed, 13 up-to-date, 70 no-source; `build-logic`: 9 executed) |
| Differing tasks | 78 of 497 (root), 6 of 9 (`build-logic`); none added or removed |
| Build code changed by the migration | 7 files, see "Migrated build logic" |
| Task inputs | One value differs: `options.tags` on all 39 `Javadoc` tasks (`MIGRATED`). Every other value is identical, including all values the migration rewrote. 3,648 values in 304 root tasks and 33 in 3 `build-logic` tasks were read through the eager-getter adapters |
| Compiled classes | All root-build classes identical. In `build-logic`, 15 classes differ from the migrated sources or the branch's Groovy DSL compiler (`MIGRATED`, `DSL-TRANSFORM`), and the 21 generated adapter classes differ in a version string (`VERSION-STRING`) |
| Jars | All root-build jars identical except the internal bootstrap jar, which differs only in its `previous-compilation-data.bin` entry (`UPSTREAM`). `build-logic.jar` differs in the 36 classes above (`UPSTREAM`) |
| Javadoc output | Identical in every module |
| Other outputs | `previous-compilation-data.bin` of 26 `GroovyCompile` and 11 `JavaCompile` tasks (`COMPILE-STATE`) |

## Migrated build logic

| Edit | Task | In the `assemble` graph? | Result |
|---|---|---|---|
| `options.compilerArgs << '-Xlint:deprecation'` → `.add(…)` (`org.apache.groovy-internal`) | all `JavaCompile`/`GroovyCompile` | yes | `options.compilerArgs` identical on every task. |
| `groovyOptions.forkOptions.jvmArgs += […]` → `.addAll(…)` (`org.apache.groovy-internal`) | all `GroovyCompile` | yes | `forkOptions.jvmArgs` identical on every task. |
| `arguments += ["-visitor", "-no-listener"]` → `.addAll(…)` (`org.apache.groovy-core`) | `:generateGrammarSource` | yes | `arguments` identical; generated parser sources identical. |
| `outputDirectory.canonicalPath` → `outputDirectory.get().asFile.canonicalPath` in a `doLast` (`org.apache.groovy-core`) | `:generateGrammarSource` | yes | Outputs identical. |
| three `addStringOption('tag', …)` → `tags = [...]`; `classpath += file(…)` → `classpath.from(…)` (`org.apache.groovy-documented`) | all `Javadoc` (39) | yes | **Behaviour change**: javadoc receives `-tag` for `apiNote`, `implSpec` and `implNote` instead of `implNote` only, because each `addStringOption('tag', …)` call replaced the previous one. `classpath` identical. Javadoc output identical. |
| `options.forkOptions.jvmArgs += […]` → `.addAll(…)` on `compileTestGroovy` (`org.apache.groovy-base`) | `:compileTestGroovy` | **no** | Not exercised by this comparison. |
| `jvmArgs += […]` → `.addAll(…)` (`subprojects/groovy-console`, task `console`) | `:groovy-console:console` | **no** | Not exercised. |
| `jvmArgs += "--enable-preview"` → `.add(…)` (`subprojects/tests-preview`, `Test`) | `:tests-preview:test` | **no** | Not exercised. |
| `je.args.asList()` → `je.args.get()` in a `println` (`PerformanceTestsExtension`) | `performanceTests` tasks | **no** | Not exercised; the class compiles differently, as expected. |

## Basis

Mnemonics are defined in the [index](README.md#reason-mnemonics).

| Mnemonic | Basis |
|---|---|
| `MIGRATED` | Root: `build/tmp/javadoc/javadoc.options` of `:javadoc` and `:groovy-json:javadoc` compared on both sides. They have the same lines except the two added `-tag` lines, though in a different order (the cause of the order was not checked). The only source file using one of the three tags is a test (`GroovyDocToolTest.java`), and the generated Javadoc of all modules is identical (one hash over every file under `build/docs/javadoc`). `build-logic`: class differences checked with `javap -v` against the edited lines: call-site names `leftShift` → `add` and `plus` → `addAll`, `tag` → `tags` with a list literal, `asFile` added for `.get().asFile`, and `getArgs(): List` + `asList` → `getArgs(): ListProperty` in `PerformanceTestsExtension`. 4 `Documented` classes have identical code (`javap -c -p`) and line numbers shifted by one, from the lines the edit added. |
| `DSL-TRANSFORM` | Verified with `javap -v`: the call-site names `forCompoundAssignment` and `toAssignmentResult` appear in 4 classes of closures whose source the migration did not edit, all with a `+=`: `srcDirs += …` (`Core` closure 2/18/22, `Tested` closures 1/8/9 and 1/8/10) and `classpath += compileJmhJava.classpath` (`Performance` closure 7). All 4 configure things outside the `assemble` graph (test source directories, the JMH classpath), so their runtime effect was **not checked**. |
| `COMPILE-STATE` | `previous-compilation-data.bin` of 26 `GroovyCompile` and 11 `JavaCompile` tasks. On every one, the two files have the same size and the same bytes in a different order; only part of the differing regions are permutations of whole 4-byte words, so "same values in a different order" was not established. 32 are identical between two baseline runs and 5 (`:compileGroovy` and the Groovy compilation of `groovy-console`, `groovy-docgenerator`, `groovy-groovydoc`, `groovy-groovysh`) differ between them too. Compiled classes identical. Cause **not checked**. |
| `UPSTREAM` | Root: the project's bootstrap jar packages the output directory of `:compileJava` including `build/tmp/compileJava/previous-compilation-data.bin`; checked with `zipfile`: same 4,046 entries in the same order, only that entry has a different CRC. The jar then differs as input of `:compileGroovy`, and the `.bin` file as input of `:dgmConverter`. `build-logic`: `build-logic.jar` checked with `zipfile`: same 772 entries in the same order, 36 with a different CRC (the 15 classes above and the 21 adapter classes); the adapter sources as input of `:compileJava`, the class directories on the Groovy compile classpaths, and `previous-compilation-data.bin` of `:compileJava`. |
| `VERSION-STRING` | The 21 adapter sources generated in `build-logic`. Verified with `diff`: one line per file, "Precompiled Groovy script plugins built by Gradle …"; the compiled class differs only in that string constant (`javap -v -c -p`). |
| `GRADLE-LIBS` | `build-logic` only: the installation beacon and the generated `gradle-api` jar on the classpaths of `:compileJava`, `:compileGroovy` and `:compileGroovyPlugins`. Verified by path. |

The two baseline runs also differ from each other, on 128 root tasks: one Groovy-compiled class (`groovy/cli/internal/OptionAccessor.class`) has two synthetic methods in either order, and the difference spreads through `groovy-raw.jar` to most classpaths. The first baseline run and the Provider API branch build have the same `OptionAccessor.class`, so none of the differences reported below come from it. The two `build-logic` builds of the baseline are identical.

## Task graph

No differences in either build: same tasks, same types, same `dependsOn` edges, same execution order, same outcomes.

## Differences, root build

Each row is one kind of difference; the count is the number of tasks showing it. A task can appear in more than one row.

| Task type | Difference | Tasks | Reason |
|---|---|---|---|
| `Javadoc` | input `options.tags`: `[]` → `[apiNote:a:"API Note:", implSpec:a:"Implementation Requirements:", implNote:a:"Implementation Note:"]` (read through the adapter) | 39 (all) | `MIGRATED` |
| `GroovyCompile`, `JavaCompile` | output `previous-compilation-data.bin` | 37 (26 + 11) | `COMPILE-STATE` |
| `Jar` (`:bootstrapJar`) | input `build/tmp/compileJava/previous-compilation-data.bin`; output bootstrap jar | 1 | `UPSTREAM` |
| `GroovyCompile` (`:compileGroovy`) | input bootstrap jar on `classpath` and `groovyClasspath` | 1 | `UPSTREAM` |
| `DgmConverter` (`:dgmConverter`) | input `build/tmp/compileJava/previous-compilation-data.bin` on `classpath` | 1 | `UPSTREAM` |

Union of the rows: 78 tasks.

The `tags` value in the baseline build is `[]` because the baseline code adds the `-tag` option as a string option, which `tags` does not show; `options.extraOptions` is identical on both sides. What javadoc received is in "Basis".

## Differences, `build-logic`

3 of the 9 tasks are identical (`:classes`, `:pluginDescriptors`, `:processResources`).

| Task | Difference | Reason |
|---|---|---|
| `:compileGroovyPlugins`, `:extractPluginRequests` | input script files `org.apache.groovy-{base,core,documented,internal}.gradle` | `MIGRATED` (the edited sources) |
| `:compileGroovyPlugins` | output: 10 classes of the edited scripts (`Base` closure 11, `Core` closures 15 and 15/31, `Documented` and 4 of its closures, `Internal` closures 4 and 5) | `MIGRATED` |
| `:compileGroovyPlugins` | output: 4 classes of closures with a `+=` in unedited code | `DSL-TRANSFORM` |
| `:compileGroovy` | input `PerformanceTestsExtension.groovy`; output `PerformanceTestsExtension$_version_closure3$_closure8.class` | `MIGRATED` |
| `:generatePluginAdapters` | 21 adapter sources | `VERSION-STRING` |
| `:compileJava` | input: the 21 adapter sources; output: their 21 classes and `previous-compilation-data.bin` | `UPSTREAM` |
| `:compileJava`, `:compileGroovy`, `:compileGroovyPlugins` | input `classpath` | `GRADLE-LIBS` (and `UPSTREAM` for the `build/classes/…` directories) |
| `:jar` | 36 classes as input; output `build-logic.jar` | `UPSTREAM` |
