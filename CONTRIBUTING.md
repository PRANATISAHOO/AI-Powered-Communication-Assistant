# Contributing to AI-Powered Communication Assistant

First off, thank you for considering contributing to AI-Powered Communication Assistant! It's people like you that make this project such a great tool.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
  - [Reporting Bugs](#reporting-bugs)
  - [Suggesting Enhancements](#suggesting-enhancements)
  - [Pull Requests](#pull-requests)
- [Style Guidelines](#style-guidelines)
  - [Git Commit Messages](#git-commit-messages)
  - [Python Style Guide](#python-style-guide)
  - [JavaScript Style Guide](#javascript-style-guide)
- [Development Setup](#development-setup)

## Code of Conduct

This project and everyone participating in it is governed by our Code of Conduct. By participating, you are expected to uphold this code. Please report unacceptable behavior to the project maintainers.

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check the existing issues to avoid duplicates. When you create a bug report, include as many details as possible:

- **Use a clear and descriptive title**
- **Describe the exact steps to reproduce the problem**
- **Provide specific examples**
- **Describe the behavior you observed and what you expected**
- **Include screenshots if relevant**
- **Include your environment details** (OS, Python version, Node.js version, etc.)

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion:

- **Use a clear and descriptive title**
- **Provide a detailed description of the suggested enhancement**
- **Explain why this enhancement would be useful**
- **Include examples of how it would work**

### Pull Requests

1. **Fork the repository** and create your branch from `main`
2. **Make your changes** following our style guidelines
3. **Add tests** if you're adding functionality
4. **Ensure tests pass** by running the test suite
5. **Update documentation** as needed
6. **Write clear commit messages** following our guidelines
7. **Submit a pull request** with a clear title and description

#### Pull Request Process

1. Update the README.md with details of changes if applicable
2. The PR will be merged once you have the sign-off of at least one maintainer
3. Make sure your code lints without errors
4. Include relevant issue numbers in the PR description

## Style Guidelines

### Git Commit Messages

- Use the present tense ("Add feature" not "Added feature")
- Use the imperative mood ("Move cursor to..." not "Moves cursor to...")
- Limit the first line to 72 characters or less
- Reference issues and pull requests after the first line
- Consider starting the commit message with an applicable emoji:
  - 🎨 `:art:` when improving the format/structure of the code
  - 🐛 `:bug:` when fixing a bug
  - ✨ `:sparkles:` when adding a new feature
  - 📝 `:memo:` when writing docs
  - 🔥 `:fire:` when removing code or files
  - ✅ `:white_check_mark:` when adding tests
  - 🔒 `:lock:` when dealing with security
  - ⬆️ `:arrow_up:` when upgrading dependencies

### Python Style Guide

- Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) style guide
- Use 4 spaces for indentation
- Maximum line length of 88 characters (Black formatter default)
- Use meaningful variable and function names
- Add docstrings to functions and classes
- Use type hints where applicable

Example:

```python
def analyze_sentiment(text: str) -> str:
    """
    Analyze the sentiment of the given text.
    
    Args:
        text: The input text to analyze
        
    Returns:
        The sentiment classification (POSITIVE, NEGATIVE, NEUTRAL)
    """
    # Implementation here
    pass
```

### JavaScript Style Guide

- Follow the [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
- Use 2 spaces for indentation
- Use semicolons
- Use ES6+ features
- Use meaningful variable and function names
- Add JSDoc comments for functions

Example:

```javascript
/**
 * Handle email resolution
 * @param {string} emailId - The ID of the email to resolve
 * @returns {Promise} A promise that resolves when the email is marked as resolved
 */
function handleResolve(emailId) {
  // Implementation here
}
```

## Development Setup

### Prerequisites

- Python 3.8+
- Node.js 16+
- MongoDB (local or Atlas)
- OpenAI API key

### Setup Steps

1. **Clone your fork:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/AI-Powered-Communication-Assistant.git
   cd AI-Powered-Communication-Assistant
   ```

2. **Install dependencies:**
   ```bash
   # Python dependencies
   pip install -r requirements.txt
   
   # Node.js dependencies
   npm install
   ```

3. **Set up environment variables:**
   ```bash
   cp .env.example .env
   # Edit .env with your credentials
   ```

4. **Run tests:**
   ```bash
   # Python tests (if available)
   pytest
   
   # React tests
   npm test
   ```

5. **Start development servers:**
   ```bash
   # Backend
   python app.py
   
   # Frontend (in a new terminal)
   npm start
   ```

## Testing

- Write unit tests for new functionality
- Ensure all tests pass before submitting a PR
- Aim for high test coverage

## Documentation

- Update README.md if you change functionality
- Add inline comments for complex logic
- Update API documentation for new endpoints
- Keep docstrings up to date

## Questions?

Feel free to open an issue with your question or reach out to the maintainers.

---

Thank you for contributing! 🎉
