# Task graph and task input/output differences: kafka, baseline build (Gradle 9.9.2) vs Provider API branch build

| | Baseline build | Provider API branch build |
|---|---|---|
| Code | baseline commit `4746ada405` ("Upgrade Baseline Gradle") | migration branch tip `90f39bd803` (`gradle-10-migration/20260615-2121-g951-to-PAPI-20260609`) |
| Gradle | `9.9.2` (release) | `10.0.0-20261126124457+0000` (built from the Provider API migration branch, revision `018f16a2641`) |
| JVM | Temurin 21.0.11 | Temurin 21.0.11 |
| Tasks in graph | 456 | 456 |
| Build result | passed | passed |

One eager getter returns a different value: `JavaExec.defaultCharacterEncoding` is `UTF-8` in the baseline build and `null` in the Provider API branch build (`EAGER-DEFAULT`), on the 8 code generators, with no visible effect on what they generate. No build product differs because of the distribution.

Both builds ran `clean assemble --no-scan --no-build-cache --no-configuration-cache -I task-dump.init.gradle`, each with its distribution's `bin/gradle`. No workaround was needed. kafka has no `buildSrc` and no included builds. The baseline worktree has one local edit, the wrapper pointing at 9.9.2, which these runs do not use.

## Summary

| Area | Result |
|---|---|
| Task graph | Same 456 tasks, same types, same dependency edges, same planned order |
| Task outcomes | Same on every task (337 executed, 31 up-to-date, 87 no-source, 1 skipped) |
| Differing tasks | 120 of 456; none added or removed |
| Build code changed by the migration | Root `build.gradle` (+16/−15), see "Migrated build logic" |
| Task inputs | One value differs: `defaultCharacterEncoding` on the 8 `JavaExec` tasks (`EAGER-DEFAULT`). The 77 compiler-argument values the migration rewrote are identical. 1,264 values in 222 tasks were read through the eager-getter adapters |
| Compiled classes | All identical |
| Jars | 71 of 72 jar files differ, only in entry timestamps (`BUILD-TIME`); one is byte-identical |
| Other outputs | `previous-compilation-data.bin` of 32 `JavaCompile` tasks (`COMPILE-STATE`) |

## Migrated build logic

| Edit | Tasks affected | Result |
|---|---|---|
| `options.compilerArgs << …` / `+= […]` → `.add(…)` / `.addAll(…)` | 71 `JavaCompile`, 3 `ScalaCompile` | `options.compilerArgs` has the same values in the same order on every task. Example, `:clients:compileJava`: `-encoding UTF-8 -Xlint:all -Xlint:-serial -Xlint:-try -Werror` on both sides. |
| `scalaCompileOptions.additionalParameters += […]` → `.add(…)` / `.addAll(…)` | 3 `ScalaCompile` | `scalaCompileOptions.additionalParameters` identical on every task. |
| `options.compilerArgs << "-Xlint:-cast"` → `.add(…)` in `:jmh-benchmarks` | 1 `JavaCompile` | Identical. |

Not exercised: branches that depend on build properties left at their defaults (the Scala optimizer modes `method` and `inline-*`, and `keepAliveMode=SESSION`), and the test compile tasks, which `assemble` does not run.

## Basis

Mnemonics are defined in the [index](README.md#reason-mnemonics).

| Mnemonic | Basis |
|---|---|
| `EAGER-DEFAULT` | Read through `JavaExec_Adapter`: `"UTF-8"` in the baseline build, `null` in the Provider API branch build; kafka sets it nowhere. In the Gradle source, 9.9.2 `JvmOptions` puts `file.encoding = Charset.defaultCharset().name()` into its immutable system properties, which the eager getter returns; in the branch (`018f16a2641`), `JavaForkOptions.getDefaultCharacterEncoding()` is a `Property<String>` without a convention. A minimal build calling the old getter from a class compiled against 9.9.2 prints `UTF-8` on 9.9.2 and `null` on the branch build. The branch's `JvmOptions` still puts the default charset into `file.encoding`, so the forked generator most likely runs with the same encoding; that was **not checked** at runtime. The generated sources are identical on both sides. |
| `BUILD-TIME` | The project sets `preserveFileTimestamps = true`. Checked with `zipfile` for all 72 jars, first baseline run vs Provider API branch build: 71 have the same entries in the same order with the same sizes and CRCs, and differ only in entry timestamps; the empty root jar is byte-identical. The jars differ between two baseline runs too. |
| `COMPILE-STATE` | `previous-compilation-data.bin` of 32 `JavaCompile` tasks. 31 have the same size and the same bytes in a different order, and are identical between two baseline runs; only part of their differing regions are permutations of whole 4-byte words, so "same values in a different order" was not established. The 32nd, `:jmh-benchmarks:compileJava`, has different bytes of the same size and differs between two baseline runs too. Compiled classes identical. Cause **not checked**. |
| `UPSTREAM` | Verified by path: every other changed input or output file is one of the `BUILD-TIME` jars or a copy of one (`copyDependantLibs`, the shadow jars' inputs). |

## Task graph

No differences: same 456 tasks, same types, same `dependsOn` edges, same execution order, same outcomes.

## Differences

Each row is one kind of difference; the count is the number of tasks showing it. A task can appear in more than one row.

| Task type | Difference | Tasks | Reason |
|---|---|---|---|
| `JavaExec` (`processMessages`) | input `defaultCharacterEncoding`: `"UTF-8"` → `null` (read through the adapter) | 8 of 8 | `EAGER-DEFAULT` |
| `Jar` (70 of 71), `ShadowJar` (2 of 2) | output jar differs only in entry timestamps; for `:jmh-benchmarks:shadowJar`, also its input jars | 72 | `BUILD-TIME` |
| `JavaCompile` | output `previous-compilation-data.bin` | 32 | `COMPILE-STATE` |
| `JavaExec` (`processMessages`) | `classpath` contains the `generator` jar | 8 | `UPSTREAM` |
| `JavaCompile` (5), `ScalaCompile` (1) | `classpath` contains the `kafka-clients` jar | 6 | `UPSTREAM` |
| `Copy` (`copyDependantLibs`) | copies of project jars in `dependant-libs-*` | 6 | `UPSTREAM` |

Union of the rows: 120 tasks (72 jar tasks, 34 compile tasks, 8 `JavaExec`, 6 `Copy`).
