# Internal Rep Copilot - Automation Testing

This project is an automation testing suite for the Internal Rep Copilot application using Playwright and Pytest, following the Page Object Model (POM) design pattern.

## Structure
- `pages/`: Page Object classes for each application page/component
- `tests/`: Test cases using Pytest
- `.github/copilot-instructions.md`: Copilot custom instructions

## Setup
1. Python 3.7+
2. Install dependencies:
   ```sh
   pip install -r requirements.txt
   playwright install
   ```

## Run Tests
```sh
pytest
```

## Notes
- Use Pytest fixtures for setup/teardown.
- Add new page objects in `pages/`.
- Add new tests in `tests/`.
