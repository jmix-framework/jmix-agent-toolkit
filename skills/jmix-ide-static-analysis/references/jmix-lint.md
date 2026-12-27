# Jmix Lint

Part of `jmix-ide-static-analysis`. Read this before you run Jmix Lint at
Gate 1.

Jmix Lint runs Jmix Studio's inspections in Gradle, with Studio's rule IDs. It
reads the compiled classes and the resources of the whole project, so it also
finds what your change broke in files you did not touch: a role or menu that
names a view you renamed, a view bound to an attribute you removed.

## Run it

After your last edit, from the project directory:

```bash
./gradlew --no-daemon jmixLint -PjmixLint.baseline=build/agent-lint-baseline.json -PjmixLint.failOnSeverity=WARNING -PjmixLint.ignoreFailures=false
```

In a project with several modules (the root `settings.gradle` has `include` or
`includeBuild` lines), from the root directory, with `jmixLintAll` instead of
`jmixLint`. It checks every module, those of included builds too:

```bash
./gradlew --no-daemon jmixLintAll -PjmixLint.baseline=build/agent-lint-baseline.json -PjmixLint.failOnSeverity=WARNING -PjmixLint.ignoreFailures=false
```

- It compiles first. A compile error stops it: fix that first.
- `-PjmixLint.baseline=...` is the file you recorded before your first edit.
  Findings it records were there before you; they are not printed.
- `-PjmixLint.failOnSeverity=WARNING`: the build fails on new findings of
  severity `ERROR` (Jmix fails at runtime) and `WARNING` (the application
  works, but wrongly). `INFO` findings, such as redundant declarations, don't
  fail it: fix those in code you wrote. `-PjmixLint.ignoreFailures=false`: the
  project's own settings can't hide them. Type both every time.
- It passes only with `BUILD SUCCESSFUL`. A failed run says
  `Jmix Lint found N problem(s) with severity WARNING or higher`.

## Read the findings

Each finding is one line, often with a hint under it:

```
/home/dev/company/src/main/java/com/company/view/UserDetailView.java:104:18: ERROR [JmixInvalidInstalledDelegate] Unable to find installation point for delegate
    Hint: Did you mean validator? Valid subjects of io.jmix.flowui.component.textfield.JmixPasswordField: statusChangeHandler, validator.
```

- File (its absolute path), line, column, severity, rule ID, message. The
  `Hint:` line says what the fix needs: the valid values, a full class name, a
  message key and the file to add it to. When it lists valid values, use one
  of them; do not invent another.
- Every printed finding is new since your baseline: your change caused it,
  whatever file it is in. Fix it in the code you wrote, or in the code your
  change broke.
- A hint that ends with `which of them are new can't be told`: you added a
  finding of the same kind as one that was there before, in the same method or
  element. Fix the one you added; it may be reported at the line of the old
  one.
- `Jmix Lint: N more findings not printed`: read all of them in the report the
  summary line names, `build/reports/jmix-lint/jmix-lint.json` of the project (with
  `jmixLintAll`, `build/reports/jmix-lint-all/jmix-lint.json` at the root). Its
  `findings` are the new ones, each with `file`, `line`, `ruleId`, `message`
  and `hint`.
- The summary line, such as `Jmix Lint: 67 rules, 0 errors, 2 warnings, 0
  infos, 191 in baseline. Report: ...`, counts the new findings. `in baseline`
  counts those that were there before you: they are not yours to fix, unless
  the task is to fix them (see **When the task is to fix existing findings**).
- `Jmix Lint rule <id> failed`: the rule crashed. It is not a finding in your
  code: quote it in your report and go on.
- `N finding(s) of the baseline ... are no longer found. Run jmixLintBaseline
  to update it.`: your change fixed findings that were there before. Say so in
  your report. Do not run `jmixLintBaseline`.

Fix, then run the same command again, until it passes.

A finding that grep, the framework source, or a passing test contradicts is a
false positive: leave the code, do not suppress it, and report it with that
evidence. When the IDE inspection is connected too, its finding and Jmix
Lint's with the same rule ID are one problem.

## When the task is to fix existing findings

The commands above hide the findings such a task is about: they pass while
some of them remain. Leave out your baseline, for the first list and for the
last run:

```bash
./gradlew --no-daemon jmixLint -PjmixLint.maxPrintedFindings=0 -PjmixLint.failOnSeverity=WARNING -PjmixLint.ignoreFailures=false
```

(`jmixLintAll` from the root directory in a project with several modules.)

- `-PjmixLint.maxPrintedFindings=0` prints every finding; the default stops
  at 50.
- If the task includes `INFO` findings, use `-PjmixLint.failOnSeverity=INFO`:
  with `WARNING` the run passes while they remain.
- If the summary line still counts findings `in baseline`, the project's own
  baseline (`jmix-lint-baseline.json` by default) hides them. Tell the user
  how many there are and ask whether they belong to the task.
- The task is done when this run passes, not the one with your baseline. It
  also shows any finding your fixes added. A finding you leave as a false
  positive keeps it failing: report it with your evidence.

## Without your baseline

The baseline is missing if recording it failed at the start, or if `clean`
deleted `build/`: Jmix Lint then fails with `Jmix Lint baseline ... not found.
Create it with jmixLintBaseline`. Do not record it now: it would take in your
changes and hide their findings. Run the command without
`-PjmixLint.baseline=...` instead. The project's own baseline, if it has one,
then hides the findings it records. Fix every finding in a file you created or
changed. For a finding in another file, read it: if it names something your
change renamed, removed or added, fix it; list the others in your report as
findings you did not check against a baseline.

## When it can't run

- `Task 'jmixLint' is ambiguous in root project ... Candidates are:
  'jmixLintAll', ...`: the project has several modules. Run the `jmixLintAll`
  command above.
- `Task 'jmixLintAll' not found in root project`: the project has one module.
  Run the `jmixLint` command above.
- In a composite, `Task with name 'jmixLintAnalyzeBuild' not found in project
  ':<build>'`: an included build doesn't apply Jmix Lint. Do not change the
  build files. Report Jmix Lint as unavailable and quote the error.
- `Jmix Lint <version> analyzed ..., but this build has Jmix Lint <version>`:
  the builds of a composite use different versions. Report it the same way.

## Checks it leaves to the others

Jmix Lint has no check for unresolved `msg://` keys in descriptors, a
`property` or `dataContainer` that names nothing, or CSS. The IDE inspection
and the mechanical descriptor checks still cover those; run them as before.
