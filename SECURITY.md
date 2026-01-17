# Security Policy

## Supported Versions

| Version | Supported          |
|---------|--------------------|
| 0.1.x   | ✅                  |

## Reporting a Vulnerability

If you discover a security vulnerability in Vue Task Tracker, please report it to us responsibly.

### How to Report

Please open an issue on GitLab Issues: https://gitlab.com/user4302_Projects/coding/vue-js/task-tracker/-/issues

When reporting a security vulnerability, please include:

- **Clear description** of the vulnerability
- **Steps to reproduce** the issue
- **Potential impact** of the vulnerability
- **Environment details** (browser, OS, version)
- **Any screenshots** or additional context that might help

### What to Expect

- We will acknowledge receipt of your report within 48 hours
- We will provide a detailed response within 7 days
- We will work on a fix and release it as soon as possible
- We will credit you in the security advisory (if you wish)

### Security Best Practices

This application follows these security practices:

- **Input Validation**: All user inputs are validated before processing
- **XSS Prevention**: Dynamic content is properly escaped
- **No External Dependencies**: The application uses minimal, trusted dependencies
- **Regular Updates**: Dependencies are kept up-to-date

### Disclosure Policy

We follow responsible disclosure principles:

1. **Report to us first** before public disclosure
2. **Give us reasonable time** to address the vulnerability
3. **Coordinate public disclosure** with our team
4. **Credit contributors** for responsible disclosure

### Security Features

- Form validation prevents malicious input
- No direct DOM manipulation that could lead to XSS
- Scoped CSS prevents style injection
- Modern Vue.js security features are utilized

## Security Contact

For security-related matters, please open an issue on GitLab: https://gitlab.com/user4302_Projects/coding/vue-js/task-tracker/-/issues

No email or direct messaging support is available.

Thank you for helping keep Vue Task Tracker secure! 🔒
