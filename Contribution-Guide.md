# 🛠 Contribution Guide

Welcome to the **LAG-Missionplanning** contribution guide! Follow these steps to ensure a smooth and efficient workflow while maintaining **code quality and consistency**.

---

## 📌 Table of Contents
- [🚀 Getting Started](#-getting-started)
- [📄 Code Guidelines](#-code-guidelines)
- [🩹 Linting & Formatting](#-linting--formatting)
- [✅ Commit Messages](#-commit-messages)
- [📢 Pull Request Process](#-pull-request-process)
- [📂 Project Structure](#-project-structure)
- [💬 Reporting Issues](#-reporting-issues)

---

## 🚀 Getting Started
To contribute, follow these steps:

1. **Fork the repository** by clicking the "Fork" button.
2. **Clone your fork** to your local machine:
   ```sh
   git clone https://github.com/your-username/project-name.git
   ```
3. **Create a new branch** for your feature/fix:
   ```sh
   git checkout -b feature-name
   ```
4. **Install dependencies** (including the linter & pre-commit hooks):
   ```sh
   pip install -r requirements-dev.txt
   ```

---

## 📄 Code Guidelines
- Follow **PEP 8** for Python coding standards.
- Use **meaningful variable & function names**.
- Document functions using **docstrings**.

📝 Example:
```python
def calculate_sum(a: int, b: int) -> int:
    """Returns the sum of two numbers."""
    return a + b
```

---

## 🩹 Linting & Formatting
To maintain **code quality**, we enforce linting and formatting using:
We have a pipline that automatically tests for coding ettiquete on each pull request. You can check it out [here](https://github.com/bakethi/LAG-Missionplanning/actions)

💚 **Flake8** – Linting  
💚 **Black** – Auto-formatting  
💚 **isort** – Import sorting  
💚 **Pre-commit hooks** – Automatic checks before committing  

### 🔹 **Running Linters Manually**
Before committing, run:
```sh
flake8
black . --check
isort . --check-only
```

### 🔹 **Auto-fixing Code**
To automatically fix formatting issues, run:
```sh
black .
isort .
```

### 🔹 **Setting Up Pre-Commit Hooks**
Install **pre-commit** to ensure code is linted before each commit:
```sh
pre-commit install
```
To run pre-commit manually:
```sh
pre-commit run --all-files
```

---

## ✅ Commit Messages
Follow the **Conventional Commits** style for better commit history:

📝 **Format:**  
```
<type>(scope): short description
```

📝 **Example:**
```
feat(auth): add user login feature
fix(api): resolve timeout issue
docs(readme): update installation steps
```

| Type  | Meaning |
|-------|---------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation changes |
| `style` | Code style (formatting, missing semicolons) |
| `refactor` | Code restructuring (no feature change) |
| `test` | Adding/updating tests |
| `chore` | Misc tasks (e.g., build scripts) |

---

## 📢 Pull Request Process
1. Ensure your **branch is up to date** with `main`:
   ```sh
   git checkout main
   git pull origin main
   git merge feature-name
   ```
2. **Run tests & linters** before pushing:
   ```sh
   pytest  # If tests exist
   flake8
   black . --check
   isort . --check-only
   ```
3. **Push changes to your branch**:
   ```sh
   git push origin feature-name
   ```
4. **Create a Pull Request (PR)**:
   - Title: **"feat: add login system"**
   - Description: Explain what and why changes were made.
   - Reference issues if applicable: **"Closes #12"**

---

## 📂 Project Structure
```
/project-name
│── /algorithms            # Implementation of PPO and MPPO
│── /assets                # Gifs and Images for the readme
│── /docs                  # old readme's
│── /envs                  # core of the project
│── /renders               # visualization scripts via TacView
│── /runner                # OpenAI base framework for rl agent training
│── /scripts               # bash scripts for different experiments
│── /tests                 # Test cases
│── config.py              # different parsers
```

## 💬 Reporting Issues
If you encounter a bug or have a feature request:

1. **Search existing issues** to avoid duplicates.
2. **Create a new issue** with:
   - Steps to reproduce
   - Expected vs. actual behavior
   - Screenshots/logs (if applicable)

---

🚀 **Thank you for contributing!** Follow these guidelines to keep our project clean, efficient, and maintainable.  
For any questions, open a [Discussion](https://github.com/org/repo/discussions) or reach out to the maintainers. 🎯  
