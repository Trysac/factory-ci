# factory-ci

Reusable GitHub Actions workflows for the repositories built by the
[autonomous software factory](https://trysac.github.io/autonomous-software-factory/). Each generated repository's
`.github/workflows/ci.yml` calls one of them, so the CI of every repository changes with one release here instead of
one pull request per repository.

| Workflow | For | Jobs |
| --- | --- | --- |
| `python.yml` | Python libraries | local gates on Linux and Windows, Python 3.11-3.13; CI-only conformance tier with Semgrep CE and OSV-Scanner; gitleaks |
| `typescript.yml` | TypeScript libraries | local gates; CI-only conformance tier with the scanners; gitleaks |
| `go.yml` | Go libraries | local gates on Linux and Windows; CI-only conformance tier with the scanners; gitleaks |
| `rust.yml` | Rust libraries | local gates on Linux and Windows (rustup stable, cargo-llvm-cov and cargo-audit pinned like the gates image); CI-only conformance tier with the scanners; gitleaks |
| `java.yml` | Java libraries | local gates on Linux and Windows (Temurin 21 through setup-java, Maven plugins pinned in each pom.xml); CI-only conformance tier with the scanners and the dependency audit; gitleaks |
| `csharp.yml` | C# (.NET 10) libraries | local gates on Linux and Windows (the SDK of the repository's global.json through setup-dotnet, NuGet packages locked per project); CI-only conformance tier with the scanners; gitleaks |
| `kotlin.yml` | Kotlin libraries | local gates on Linux and Windows (Temurin 21 through setup-java, the repository's Gradle wrapper checked by wrapper-validation, plugins and libraries pinned in build.gradle.kts and gradle.lockfile); CI-only conformance tier with the scanners and the dependency audit; gitleaks |
| `cpp.yml` | C++ libraries | local gates on Linux (LLVM 23 from apt.llvm.org, Doxygen 1.18.0 checked by SHA-256, vcpkg at the repository's builtin-baseline; Windows pending); CI-only conformance tier with the scanners and the dependency audit; gitleaks |
| `php.yml` | PHP libraries | local gates on Linux and Windows (PHP 8.4, Composer 2 and pcov through setup-php; PHPUnit, PHPStan and PHP-CS-Fixer pinned by the repository's composer.lock); CI-only conformance tier with the scanners and the dependency audit; gitleaks |
| `ruby.yml` | Ruby gems | local gates on Linux and Windows (Ruby 4.0 and its Bundler through setup-ruby; RuboCop, RSpec, SimpleCov, YARD and bundler-audit pinned by the repository's Gemfile.lock, installed frozen); CI-only conformance tier with the scanners; gitleaks |
| `dart.yml` | Dart packages | local gates on Linux and Windows (Dart 3.14.0 through setup-dart; package:test, package:coverage, package:lints and kiri_check pinned with their SHA-256 by the repository's pubspec.lock, fetched with --enforce-lockfile); CI-only conformance tier with the scanners; gitleaks |
| `scala.yml` | Scala libraries | local gates on Linux and Windows (Temurin 21 through setup-java, the sbt launcher through setup-sbt starting the sbt version the repository pins; plugins and libraries pinned in project/plugins.sbt, build.sbt and build.sbt.lock); CI-only conformance tier with the scanners and the dependency audit; gitleaks |
| `elixir.yml` | Elixir libraries | local gates on Linux and Windows (Elixir 1.20 on Erlang/OTP 29 with Hex and rebar3 through setup-beam; Credo, Dialyxir, StreamData and mix_audit pinned by the repository's mix.lock, fetched with `--check-locked`); CI-only conformance tier with the scanners; gitleaks |
| `bash.yml` | Bash command-line tools | local gates on Linux and Windows (Git Bash) with shellcheck 0.12.0 and bats-core 1.14.0 checked by SHA-256; CI-only conformance tier with the scanners; gitleaks |
| `webapp.yml` | Vite + React web apps | local gates, including Playwright, axe and Lighthouse budgets; gitleaks |

The workflows never contain a repository's gates: they run the repository's own `scripts/check`, so a repository
created before a release keeps running its own gates under the new CI.

## Releases

Callers use the major tag (`@v1`). A compatible change moves `v1` to the new release; a breaking change gets `v2`
and the factory moves its repositories with `fabrica fleet`.

MIT licensed.
