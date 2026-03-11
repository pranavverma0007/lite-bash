# Contributing to lite-bash

Thank you for your interest in contributing! 🎉

## 📋 Table of Contents
- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Branch Naming Rules](#branch-naming-rules)
- [File Naming Rules](#file-naming-rules)
- [Commit Message Standards](#commit-message-standards)
- [Pull Request Process](#pull-request-process)
- [Coding Standards](#coding-standards)

---

## Code of Conduct
Please read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) before contributing.

---

## Getting Started
1. Fork the repository
2. Clone your fork:
   git clone https://github.com/YOUR_USERNAME/lite-bash.git
3. Create a new branch (see Branch Naming Rules below)
4. Make your changes
5. Run tests: make test
6. Push and open a Pull Request

---

## Branch Naming Rules

All branches must follow this pattern:

  <type>/<short-description>

| Type       | When to use                                 | Example                          |
|------------|---------------------------------------------|----------------------------------|
| feat/      | Adding a new feature                        | feat/syntax-highlighting         |
| fix/       | Fixing a bug                                | fix/cursor-jump-bug              |
| docs/      | Documentation only changes                  | docs/update-readme               |
| refactor/  | Code restructuring (no behavior change)     | refactor/editor-loop             |
| test/      | Adding or fixing tests                      | test/keybinding-unit-tests       |
| chore/     | Maintenance tasks (deps, configs, CI)       | chore/update-makefile            |
| hotfix/    | Urgent production fix                       | hotfix/crash-on-empty-file       |

Rules:
- Use lowercase only
- Use hyphens (-), never underscores or spaces
- Keep it short and descriptive (2–5 words max)
- Never commit directly to `main` or `develop`

---

## File Naming Rules

| File Type        | Convention          | Examples                          |
|------------------|---------------------|-----------------------------------|
| C source files   | snake_case.c        | editor.c, key_bindings.c          |
| C header files   | snake_case.h        | editor.h, syntax_highlight.h      |
| Test files       | test_<module>.c     | test_editor.c, test_syntax.c      |
| Shell scripts    | snake_case.sh       | build.sh, install.sh              |
| Docs             | snake_case.md       | architecture.md, installation.md  |
| Config files     | lowercase           | .gitignore, Makefile              |

Rules:
- No spaces in any file or folder names
- No capital letters except for root-level meta files (README, LICENSE, etc.)

---

## Commit Message Standards

Follow the Conventional Commits specification:

  <type>(scope): <short description>

  [optional body]

  [optional footer]

Examples:
  feat(editor): add line number display
  fix(syntax): handle empty file edge case
  docs(readme): add installation steps
  chore(ci): add GitHub Actions workflow

Rules:
- Use present tense ("add feature", not "added feature")
- Keep the subject line under 72 characters
- Reference issues in footer: Closes #12

---

## Pull Request Process

1. Ensure your branch is up-to-date with `develop`
2. Fill in the Pull Request template completely
3. Link any related issues
4. Request at least 1 reviewer
5. All CI checks must pass before merging
6. Use **Squash and Merge** to keep history clean

---

## Coding Standards

- Follow C99 standard
- Max line length: 80 characters
- Use 4 spaces for indentation (no tabs)
- Every function must have a header comment
- No warnings allowed at compile time (`-Wall -Wextra`)
