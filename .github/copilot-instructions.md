## Purpose
Short, actionable guidance to help AI coding agents work productively in this repository.

## Repo snapshot (important files)
- Top-level: `HelloWorld.java` — simple exercise-style Java program (no package declaration).
- `hw-0-ophir-fray/` — student/homework folder with:
  - `README.md` (minimal)
  - `src/HelloWorld.java` (another small Java file, no package)
  - `word_file.txt` (data file; typically not source)

## Big picture
- This is a tiny Java learning repository (multiple copies of trivial HelloWorld programs).
- There are no build system files (no Maven/Gradle), no packages, and no tests. Changes should preserve the simple Java execution model used here (compile then run with `javac`/`java`).

## How to build & run (explicit examples)
- Run the top-level program (from repo root):

  ```powershell
  javac HelloWorld.java
  java HelloWorld
  ```

- Build and run the student module file (no package):

  ```powershell
  javac -d out hw-0-ophir-fray/src/HelloWorld.java
  java -cp out HelloWorld
  ```

Notes: because these source files lack package declarations, compiled .class files are expected at the top level of the classpath. If you add packages, update the file paths and classpaths accordingly.

## Conventions & patterns discovered
- Files are plain Java source files (no package statements). Keep this when making small fixes or examples.
- Indentation is inconsistent between files (some use tabs, some spaces). Preserve the existing indentation style of the file you edit.
- No automated tests or CI are present — prefer small, local verification runs (compile + run) and add tests only if a build system is introduced.

## What an AI agent should do (practical rules)
1. Prefer minimal, local changes: edit the relevant `.java` file and ensure it still compiles with `javac`.
2. When adding new Java files, either follow the existing no-package style or add a package and create/adjust directories and compile/run commands accordingly.
3. Preserve file-level indentation and simple stdout-based behavior used in examples. Avoid introducing frameworks or build tools without explicit user instruction.
4. When touching `hw-0-ophir-fray`, assume these are student-submitted exercises — keep changes non-destructive and mention any behavioral changes in the PR description.

## Integration & external deps
- There are no external dependencies configured. If you introduce libraries, add a brief note in this file describing how to build (e.g., a simple Gradle/Maven snippet) and include the new build files in the commit.

## Helpful examples (from this repo)
- To fix or change output in `hw-0-ophir-fray/src/HelloWorld.java`, open that file, edit System.out.println lines, then run the two-step compile/run shown above.
- To add a small program demonstrating input, create a new `.java` in `hw-0-ophir-fray/src/`, keep it package-less or add `package` and corresponding folder layout; include exact `javac` and `java` commands in the commit message.

## When to ask for clarification
- If you need to add a build tool, tests, or refactor to packages — ask the repo owner before making the change.
- If you encounter missing Java version assumptions, ask which Java target/version to use (default: latest stable or Java 8 if user does not specify).

---
If anything here is inaccurate or you'd like the agent to follow stricter rules (e.g., always introduce Maven/Gradle), tell me what to change and I will update this file.
