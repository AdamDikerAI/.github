# Contributing to AdamDikerAI Projects

Thank you for your interest in contributing to AdamDikerAI! We welcome contributions from the community.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [How to Contribute](#how-to-contribute)
- [Development Workflow](#development-workflow)
- [Commit Guidelines](#commit-guidelines)
- [Pull Request Process](#pull-request-process)
- [Issue Guidelines](#issue-guidelines)
- [Community](#community)

## 📜 Code of Conduct

This project and everyone participating in it is governed by our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to opensource@github.com.

## 🚀 Getting Started

1. **Fork the repository** you want to contribute to
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/YOUR-USERNAME/REPOSITORY-NAME.git
   cd REPOSITORY-NAME
   ```
3. **Add upstream remote**:
   ```bash
   git remote add upstream https://github.com/AdamDikerAI/REPOSITORY-NAME.git
   ```
4. **Create a branch** for your changes:
   ```bash
   git checkout -b feature/your-feature-name
   ```

## 🤝 How to Contribute

### Reporting Bugs

- Use the bug report template when creating an issue
- Include a clear title and description
- Provide steps to reproduce the issue
- Include relevant code samples, error messages, and screenshots
- Specify your environment (OS, browser, versions, etc.)

### Suggesting Enhancements

- Use the feature request template
- Provide a clear use case and rationale
- Describe the expected behavior
- Include mockups or examples if applicable

### Contributing Code

1. Check existing issues and PRs to avoid duplicates
2. Discuss major changes in an issue first
3. Follow the project's coding style and conventions
4. Write clear, documented code
5. Add tests for new features
6. Update documentation as needed

## 🔄 Development Workflow

### Branch Naming

Use descriptive branch names with prefixes:

- `feature/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation changes
- `refactor/` - Code refactoring
- `test/` - Test additions or modifications
- `chore/` - Maintenance tasks

Examples:
- `feature/add-user-authentication`
- `fix/resolve-memory-leak`
- `docs/update-installation-guide`

### Keeping Your Fork Updated

```bash
# Fetch upstream changes
git fetch upstream

# Merge upstream main into your branch
git checkout main
git merge upstream/main

# Rebase your feature branch
git checkout feature/your-feature-name
git rebase main
```

## 📝 Commit Guidelines

We follow [Conventional Commits](https://www.conventionalcommits.org/) for clear and consistent commit history.

### Commit Message Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks
- `perf`: Performance improvements
- `ci`: CI/CD changes

### Examples

```bash
feat(auth): add OAuth2 authentication support

Implemented OAuth2 flow with support for Google and GitHub providers.
Added configuration options and updated documentation.

Closes #123
```

```bash
fix(api): resolve race condition in data fetching

Fixed a race condition that occurred when multiple requests
were made simultaneously to the same endpoint.

Fixes #456
```

### Commit Message Tips

- Use imperative mood ("add" not "added" or "adds")
- Keep subject line under 50 characters
- Capitalize the subject line
- Don't end subject line with a period
- Separate subject from body with a blank line
- Wrap body at 72 characters
- Use the body to explain what and why, not how

## 🔍 Pull Request Process

1. **Ensure your code follows project standards**:
   - All tests pass
   - Code is properly formatted
   - No linting errors
   - Documentation is updated

2. **Update relevant documentation**:
   - README.md if needed
   - Inline code comments
   - API documentation
   - CHANGELOG.md (if applicable)

3. **Create a Pull Request**:
   - Use the PR template
   - Provide a clear title and description
   - Reference related issues
   - Add screenshots for UI changes
   - List breaking changes if any

4. **Address review feedback**:
   - Respond to comments promptly
   - Make requested changes
   - Push updates to your branch
   - Request re-review when ready

5. **PR Merge Requirements**:
   - At least one approval from maintainers
   - All CI checks passing
   - No merge conflicts
   - Up to date with the base branch

### PR Title Format

Follow the same format as commit messages:

```
feat: add user profile page
fix: resolve login redirect issue
docs: update API documentation
```

## 📢 Issue Guidelines

### Before Creating an Issue

- Search existing issues to avoid duplicates
- Check if the issue is already fixed in the latest version
- Gather relevant information (logs, screenshots, etc.)

### Creating a Good Issue

- Use a clear, descriptive title
- Follow the issue template
- Provide context and motivation
- Include steps to reproduce (for bugs)
- Specify expected vs actual behavior
- Add relevant labels
- Be respectful and professional

### Issue Labels

Common labels used across projects:

- `bug` - Something isn't working
- `enhancement` - New feature or request
- `documentation` - Documentation improvements
- `good first issue` - Good for newcomers
- `help wanted` - Extra attention needed
- `question` - Further information requested
- `wontfix` - This will not be worked on
- `duplicate` - This issue already exists
- `invalid` - This doesn't seem right

## 💬 Community

### Communication Channels

- **GitHub Issues**: Bug reports and feature requests
- **GitHub Discussions**: General questions and discussions
- **Pull Requests**: Code contributions and reviews

### Getting Help

- Check the project's README and documentation
- Search existing issues and discussions
- Ask questions in GitHub Discussions
- Be patient and respectful

## 🎯 Best Practices

### Code Quality

- Write clean, readable code
- Follow the project's style guide
- Add meaningful comments
- Keep functions small and focused
- Use descriptive variable and function names
- Avoid premature optimization

### Testing

- Write tests for new features
- Ensure existing tests pass
- Aim for good test coverage
- Test edge cases
- Include both unit and integration tests

### Documentation

- Update documentation with code changes
- Write clear inline comments
- Provide examples where helpful
- Keep documentation up to date
- Use proper grammar and spelling

## 🙏 Recognition

We value all contributions, no matter how small. Contributors will be recognized in:

- Repository contributors list
- Release notes (for significant contributions)
- Project documentation (when applicable)

## 📚 Additional Resources

- [GitHub Docs](https://docs.github.com/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Semantic Versioning](https://semver.org/)
- [Keep a Changelog](https://keepachangelog.com/)

## ❓ Questions?

If you have questions about contributing, please:

1. Check this guide and the project README
2. Search existing issues and discussions
3. Open a discussion or issue if needed

Thank you for contributing to AdamDikerAI! 🚀

---

<div align="center">
  <sub>Made with ❤️ by the AdamDikerAI community</sub>
</div>
