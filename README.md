# DiagScope Releases

**Will this code explain itself when it fails in production?**

DiagScope is a static analyzer for Java and Kotlin projects. It follows the real call flows (REST endpoints, Kafka
consumers, scheduled jobs, reactive handlers, plain public methods) and reports the code that goes blind when
something breaks: swallowed exceptions, ignored async results, leaking locks and connections, transactions that commit
after a caught failure, HTTP calls without timeouts, blocking calls on event loops, and more. It has **155 rules**, and
`diagscope explain <RULE_ID>` shows what each one detects, why it matters, and where its claim comes from.

It reads your source files only. It never compiles or runs your project, and nothing leaves your machine.

🌐 **Website:** <https://diagscope.github.io> · 📄 [Example report](https://diagscope.github.io/example-report.html) ·
🍺 [Homebrew tap](https://github.com/DiagScope/homebrew-tap) ·
📦 [Maven Central](https://central.sonatype.com/artifact/io.github.diagscope/diagscope-maven-plugin) ·
🧑‍💻 [Source and rule documentation](https://github.com/DiagScope/diagscope)

This repository holds the **release assets**: the runnable JAR of each version. Everything about *using* DiagScope is in
the [tap README](https://github.com/DiagScope/homebrew-tap#readme) and on the website.

---

## Pick the way that fits your project

| | Maven plugin | AI coding assistant | Standalone (Homebrew or JAR) |
|---|---|---|---|
| Best for | A Maven project where the build should fail on new problems | Code written with an assistant, checked before it says "done" | A company that does not want a new dependency in the project, CI runners, Gradle projects, one-off audits |
| What you add | A `<plugin>` in the POM | `diagscope init-agent` in the project | Nothing in the project |
| Needs this page | **No**: Maven downloads it from Central | Uses the CLI below | **Yes**: the JAR lives here |
| Java | JDK 17 or newer (the one Maven runs on) | 17 or newer | 17 or newer |

All three use the same engine and the same gate, so the tolerance you set in `diagscope.yml` applies to the build, to CI
and to the assistant alike.

---

## 1. In a Maven build

The plugin is on Maven Central (`io.github.diagscope:diagscope-maven-plugin`). No repository to add, nothing to install:

```xml
<plugin>
  <groupId>io.github.diagscope</groupId>
  <artifactId>diagscope-maven-plugin</artifactId>
  <version>0.1.8</version>
  <executions>
    <execution>
      <goals><goal>scan</goal></goals>   <!-- bound to the verify phase -->
    </execution>
  </executions>
</plugin>
```

Or run it once, without touching the POM:

```bash
mvn io.github.diagscope:diagscope-maven-plugin:0.1.8:scan -Ddiagscope.failOn=ERROR -Ddiagscope.failOnConfidence=HIGH
```

With no gate configured the build only reports. It runs per module, and one `diagscope.yml` at the repository root
governs them all. Details: the [tap README](https://github.com/DiagScope/homebrew-tap#using-it-in-a-maven-build).

---

## 2. With AI coding assistants

`diagscope init-agent` writes instructions into `AGENTS.md` (read by most assistants) and `CLAUDE.md` and, for Claude
Code, a hook that scans the changed files when a task ends and hands the findings back. The hook exists for Claude Code
only; other assistants read the instructions and may run the command, but nothing forces them to.
`diagscope scan --format AGENT` prints compact text meant for a model, not a person. With the JAR, tell it how to run
the tool:

```bash
java -jar diagscope-0.1.8.jar init-agent --command "java -jar /path/to/diagscope-0.1.8.jar"
```

See the [tap README](https://github.com/DiagScope/homebrew-tap#using-it-with-ai-coding-assistants).

---

## 3. Standalone

### Homebrew (macOS and Linux)

```bash
brew tap DiagScope/tap
brew install diagscope
diagscope --version
```

Java 17 is installed for you. Update with `brew update && brew upgrade diagscope`; the formula always points at the
newest release. `brew pin diagscope` stops it from moving.

### Manual JAR

Each release has one asset: `diagscope-<version>.jar`, a self-contained JAR with no other dependencies.

**1. Check your Java version** (17 or newer):

```bash
java -version
```

**2. Download the JAR** from the [Releases](https://github.com/DiagScope/releases/releases) page, or from the terminal:

```bash
# the newest stable release
gh release download --repo DiagScope/releases --pattern 'diagscope-*.jar'

# a specific version (the tag is the version with a "v")
gh release download v0.1.8 --repo DiagScope/releases --pattern 'diagscope-*.jar'

# without the GitHub CLI
curl -fLO https://github.com/DiagScope/releases/releases/download/v0.1.8/diagscope-0.1.8.jar
```

**3. Verify it** (optional, recommended). Each Homebrew formula records the SHA-256 of the JAR it installs:

```bash
shasum -a 256 diagscope-0.1.8.jar        # macOS
sha256sum diagscope-0.1.8.jar            # Linux
```

The expected value is the `sha256` line of
[`Formula/diagscope.rb`](https://github.com/DiagScope/homebrew-tap/blob/main/Formula/diagscope.rb) in the tap (the
history of that file has it for older versions).

**4. Run it**, and optionally add an alias so you can type `diagscope`:

```bash
java -jar diagscope-0.1.8.jar --version
java -jar diagscope-0.1.8.jar scan --project /path/to/project

alias diagscope='java -jar /path/to/diagscope-0.1.8.jar'
```

---

## First scan

```bash
diagscope scan --project /path/to/project
```

No build step is needed. Reports land in `target/diagscope/` (Maven) or `build/diagscope/` (Gradle): `report.html`
(interactive, open it in a browser), `report.md`, and `result.json`. Other formats: `SARIF` (GitHub code scanning and most
review tools) and `AGENT` (compact text for a model). For plain libraries, or code no endpoint reaches, add
`--entrypoint PUBLIC_METHOD`. Use `diagscope explain <RULE_ID>` to understand any finding.

---

## Adopting it on a project that already has findings

A first scan of a large, older project reports a lot. You do not have to fix it all to start using it:

```bash
# record today's findings as the baseline, then judge only what is new
diagscope scan --project . --update-baseline
diagscope scan --project . --baseline --fail-on ERROR --fail-on-confidence HIGH

# or judge only what a pull request touches
diagscope scan --project . --changed-since origin/main --fail-on ERROR
```

A project can also keep its tolerance in `diagscope.yml` (a `gate:` section with minimum severity and confidence,
per-severity limits and named profiles) and run `diagscope scan --project .` with no gate flag. A finding that is a false
alarm for your code can be waived with a reason and an expiry date. Details:
[the gate](https://github.com/DiagScope/homebrew-tap#setting-the-tolerance-the-gate) and
[suppressing findings](https://github.com/DiagScope/homebrew-tap#suppressing-findings).

Since 0.1.8 the fingerprint of a finding is identical from one run to the next, so a baseline keeps matching.

---

## Using the JAR in CI

Download a pinned JAR in the job and run it. Pinning a version keeps results reproducible:

```yaml
- uses: actions/setup-java@v4
  with:
    distribution: temurin
    java-version: '17'
- run: |
    curl -fLO https://github.com/DiagScope/releases/releases/download/v0.1.8/diagscope-0.1.8.jar
    java -jar diagscope-0.1.8.jar scan --project . --format HTML,JSON,SARIF --fail-on ERROR --fail-on-confidence HIGH
- uses: actions/upload-artifact@v4
  if: always()
  with:
    name: diagscope
    path: target/diagscope/
```

---

## What changed lately

Highlights only. Every release's page has its notes, and the
[changelog](https://github.com/DiagScope/diagscope/blob/main/CHANGELOG.md) has all of them.

- **0.1.8**: fewer false alarms. A lock taken in a try-with-resources (`try (KeyLock.AutoUnlock held = lock.lock(key))`)
  is no longer reported as leaked, and the same kind of correction landed in the async, query-concatenation and
  failure-conversion rules. The evidence of a finding is now identical from one run to the next, so baselines keep
  matching.
- **0.1.7**: new rule `CAUSE_LOST_ON_RETHROW` (an exception rethrown without its cause). Eight rules were re-read
  against Spring, Micrometer, OkHttp and the JDK, and four changed. Calibrated on five large open-source projects, where
  about 900 false alarms from `@Cacheable` on JPA entities, Liquibase connections and credential-named exceptions are
  gone. A project of 5,500 files that took more than nine minutes to analyze takes under one now.
- **0.1.6**: the Maven plugin is on Maven Central, under `io.github.diagscope`.
- **0.1.5**: runs on **Java 17 or newer** (it needed Java 25 before), and the first version of the Maven plugin.

---

## Versions and release notes

- Releases are tagged `v<version>`, for example `v0.1.8`.
- Versions containing `alpha`, `beta` or `rc` are published as **pre-releases**. DiagScope is in an early stage, so rules,
  report layout and options can change between versions: read the release notes before moving a pinned version.
- Older versions stay available; pin one by downloading its JAR, or with Homebrew by running `brew pin diagscope`.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `UnsupportedClassVersionError` or "class file version 61.0" | Your Java is older than 17. Install Java 17 or newer (Homebrew users get it automatically) and check `java -version`. Versions 0.1.4 and earlier need Java 25 ("class file version 69.0"). |
| `command not found: diagscope` | With Homebrew, run `brew install diagscope` and open a new terminal. With the JAR, use `java -jar …` or the alias above. |
| `gh release download` finds no release | `gh` skips pre-releases when no tag is given. Name the tag explicitly, for example `gh release download v0.1.8 …`. |
| The checksum does not match | Download again; if it still differs, do not run the file and report it to the maintainers. |
| A finding looks wrong for your code | Open an issue on [DiagScope/diagscope](https://github.com/DiagScope/diagscope/issues) with the few lines of source around it. Reports like that are how rules get corrected. |

---

## Privacy

DiagScope makes no network requests while analyzing: no telemetry, no licence checks, no update pings. Your code stays on
your machine, and the reports are written to your local disk.
