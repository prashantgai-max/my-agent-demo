# Contributing Guidelines

Thank you for considering contributing to **my-agent-demo**! We welcome contributions of all kinds, from bug fixes and documentation improvements to new features and ideas. Please take a moment to review the guidelines below to help make the contribution process smooth and efficient.

## Table of Contents
- [Code of Conduct](#code-of-conduct)
- [How to Contribute](#how-to-contribute)
  - [Reporting Bugs](#reporting-bugs)
  - [Suggesting Enhancements](#suggesting-enhancements)
  - [Submitting Pull Requests](#submitting-pull-requests)
- [Development Setup](#development-setup)
- [Style Guidelines](#style-guidelines)
- [Testing](#testing)
- [License](#license)

## Code of Conduct
We expect all contributors to follow the [Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/). By participating in this project, you agree to abide by its terms.

## How to Contribute
### Reporting Bugs
1. Search the existing issues to see if the bug has already been reported.
2. If not, open a new issue providing:
   - A clear description of the problem.
   - Steps to reproduce the bug.
   - Expected vs. actual behavior.
   - Any relevant environment details (OS, Python version, etc.).

### Suggesting Enhancements
Feel free to propose new features or improvements:
1. Check the issue tracker for existing suggestions.
2. Open a new issue with a detailed description, use‑case, and any relevant design considerations.

### Submitting Pull Requests
1. **Fork** the repository and create a new branch for your work.
2. Ensure your code follows the style guidelines (see below).
3. Write clear commit messages.
4. Include tests for new functionality when applicable.
5. Run the test suite to confirm everything passes.
6. Open a pull request targeting the `main` branch and reference any related issues (e.g., `closes #12`).

## Development Setup
```bash
# Clone the repository
git clone https://github.com/your-username/my-agent-demo.git
cd my-agent-demo

# (Optional) Create a virtual environment
python -m venv venv
source venv/bin/activate  # On Windows use `venv\Scripts\activate`

# Install dependencies
pip install -r requirements.txt
```

## Style Guidelines
- Follow PEP 8 for Python code.
- Use meaningful variable and function names.
- Keep lines under 88 characters where possible.
- Add docstrings to public functions and classes.
- Run `flake8` and `black --check` before committing.

## Testing
- Write unit tests using `pytest`.
- Place new tests in the `tests/` directory.
- Ensure the test suite passes locally:
  ```bash
  pytest
  ```

## License
By contributing, you agree that your contributions will be licensed under the same license as the project (MIT). See the `LICENSE` file for details.

---

We appreciate your help in making **my-agent-demo** better! If you have any questions, feel free to open an issue or reach out to the maintainers.
