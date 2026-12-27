# PyTemplate

[![🇬🇧 English](https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-2ea44f?style=for-the-badge)](#)
[![🇷🇺 Русский](https://img.shields.io/badge/%F0%9F%87%B7%F0%9F%87%BA%20%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-1f6feb?style=for-the-badge)](README.ru.md)

This template provides a ready-to-use structure for Python projects with pre-configured development tools, CI, and linting.

## 📦 Key Features
- Standardized project structure
- Linting and formatting tools integration
- `pre-commit` integration
- `make` integration
- `uv` as the package manager
- pytest testing setup

## 🚀 Quick Start

### 1. Clone the template
```bash
git clone https://github.com/DIMFLIX-OFFICIAL/PyTemplate.git
cd PyTemplate
```

### 2. Initialize the project
Replace the values in the following files:
- `pyproject.toml` — project name, version, description
- Update `LICENSE` if necessary

### 3. Initialize pre-commit
```bash
uvx pre-commit install
```

### 4. Initialize the detect-secrets hook
```bash
uvx detect-secrets scan > .secrets.baseline
```

## 🛠 Development Tools

### Linting and formatting
- **ruff** — automatic formatting
- **Flake8** — code style checking
- **isort** — import sorting
- **pre-commit** — a set of utilities for fixing the project


## A bit about pre-commit
| Repository/Hook             | Purpose                                                      | Configuration/Notes                                                      |
| --------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------ |
| **Bandit**                  |                                                              |                                                                          |
| `bandit`                    | Searches for vulnerabilities in Python code                  | Configuration from `pyproject.toml`                                      |
| **pre-commit-hooks**        |                                                              |                                                                          |
| `trailing-whitespace`       | Removes trailing whitespace                                  | Automatic fix                                                            |
| `check-yaml`                | Checks YAML file syntax                                      |                                                                          |
| `check-merge-conflict`      | Detects merge conflicts (`<<<<<<<`)                          |                                                                          |
| `detect-private-key`        | Detects private keys in code                                 |                                                                          |
| `debug-statements`          | Checks for debug calls (e.g., `pdb.set_trace()`)             |                                                                          |
| **pyupgrade**               |                                                              |                                                                          |
| `pyupgrade`                 | Automatically upgrades Python syntax                         | Target version: 3.11+                                                    |
| **ruff-pre-commit**         |                                                              |                                                                          |
| `ruff`                      | Code linting + formatting                                    | Auto-fix, excludes `migrations`                                          |
| **autoflake**               |                                                              |                                                                          |
| `autoflake`                 | Removes unused imports and variables                         | Automatic fix                                                            |
| **vulture**                 |                                                              |                                                                          |
| `vulture`                   | Removes "dead code"                                          |                                                                          |
| **check-jsonschema**        |                                                              |                                                                          |
| `check-github-workflows`    | Validates GitHub Actions workflow files                      |                                                                          |
| `check-dependabot`          | Validates the Dependabot configuration                       |                                                                          |
| **pygrep-hooks**            |                                                              |                                                                          |
| `python-use-type-annotations` | Checks for required type annotations                       |                                                                          |
| `python-check-blanket-noqa` | Checks for non-specific `# noqa` comments                    |                                                                          |
| **detect-secrets**          |                                                              |                                                                          |
| `detect-secrets`            | Searches for secrets (API keys, passwords)                   | Baseline file `.secrets.baseline`, excludes `package.lock.json`          |
| **pre-commit-images**       |                                                              |                                                                          |
| `optimize-png`              | Optimizes PNG images                                         | Automatic compression                                                    |
| `optimize-svg`              | Optimizes SVG files                                          | Removes metadata, minifies                                               |

## 🔄 Working with the Makefile
Main commands:
```bash
make help          # Show all commands
make fmt           # Run pre-commit on all files
make clean         # Clean temporary files
```

## 📂 Project Structure
```
.
├── .vscode/            # VS Code settings
│   ├── extensions.json # Recommended VS Code extensions for the project
│   └── settings.json   # Basic VS Code settings
├── src/                # Project source code
│   ├── __init__.py
│   └── app.py
├── tests/              # Tests
├── ruff.toml           # Ruff config
├── .pre-commit-config.yaml # pre-commit settings
├── pyproject.toml      # Project configuration
├── Makefile            # Development utilities
├── .gitignore          # Files/folders ignored by git
├── README.md           # Project documentation
└── LICENSE             # Project license
```

## 🤝 Contributing
1. Create a feature branch
2. Add tests for new features (if any)
3. Run `make fmt` before committing
4. Open a Pull Request describing the changes

## 📄 License
This project is distributed under the GNU GPL v3 license.
See the [LICENSE](LICENSE) file for details.
