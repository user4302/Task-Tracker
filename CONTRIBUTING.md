# Contributing to Vue Task Tracker 🤝

Thank you for your interest in contributing to Vue Task Tracker! This document provides guidelines and information for contributors.

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn package manager
- Basic knowledge of Vue.js, HTML, CSS, and JavaScript

### Setup

1. Fork the repository
2. Clone your fork locally:
   ```bash
   git clone https://gitlab.com/YOUR_USERNAME/vue-js/task-tracker.git
   cd task-tracker
   ```
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```

## Development Guidelines

### Code Style

This project uses ESLint and Prettier for code formatting. Please ensure your code follows the established patterns:

- Run `npm run lint` before committing to fix any linting issues
- Follow Vue.js style guidelines
- Use meaningful variable and function names
- Add comments for complex logic

### Component Structure

When creating new components:

- Use PascalCase for component names
- Include props validation
- Use scoped styles to prevent CSS conflicts
- Follow the existing component patterns in the `src/components/` directory

### Git Workflow

1. Create a new branch for your feature or bugfix:
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/your-bugfix-name
   ```

2. Make your changes and commit them with descriptive messages:
   ```bash
   git commit -m "feat: add task filtering functionality"
   # or
   git commit -m "fix: resolve task deletion confirmation issue"
   ```

3. Push to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```

4. Create a Merge Request on GitLab

## Commit Message Convention

We follow conventional commits format:

- `feat:` for new features
- `fix:` for bug fixes
- `docs:` for documentation changes
- `style:` for code formatting changes
- `refactor:` for code refactoring
- `test:` for adding tests
- `chore:` for maintenance tasks

Examples:
```
feat: add task priority levels
fix: resolve double-click event handling
docs: update installation instructions
```

## Submitting Changes

### Pull Request Process

1. Ensure your code follows the project's coding standards
2. Update documentation if necessary
3. Test your changes thoroughly
4. Submit a Merge Request with:
   - Clear title and description
   - Reference any related issues
   - Screenshots if UI changes are involved

### Code Review

All contributions require review before merging. Please:

- Respond to review comments promptly
- Make requested changes
- Keep discussions focused and constructive

## Reporting Issues

For bug reports or feature requests, please open an issue on GitLab: https://gitlab.com/user4302_Projects/coding/vue-js/task-tracker/-/issues

When reporting issues, please include:

- Clear description of the problem
- Steps to reproduce
- Expected vs actual behavior
- Environment details (browser, OS, Node.js version)
- Screenshots if applicable

## Questions and Support

For any questions about contributing or the project, please open an issue on GitLab: https://gitlab.com/user4302_Projects/coding/vue-js/task-tracker/-/issues

No email or direct messaging support is available.

## License

By contributing to this project, you agree that your contributions will be licensed under the MIT License.

Thank you for contributing! 🎉
