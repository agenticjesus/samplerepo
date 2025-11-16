# Agentic Coding Best Practices & Guidelines

A comprehensive collection of best practices, guidelines, and rules for AI-powered coding assistants. This repository helps AI agents consistently produce high-quality, maintainable, and secure code.

## 📋 Overview

This repository provides structured guidelines for agentic coding tools like:
- **Cursor** (uses `.cursorrules`)
- **Continue.dev** (uses `.continue/` directory)
- **Claude Code** and other AI coding assistants

The rules are designed to help AI agents understand your project standards, make better decisions, and write code that aligns with industry best practices.

## 🎯 Purpose

Rules serve as essential building blocks that:
- Shape how AI assistants interpret your requests
- Ensure consistency across generated code
- Prevent common security vulnerabilities
- Maintain code quality and readability
- Follow established architectural patterns
- Improve collaboration between humans and AI

## 📁 Repository Structure

```
.
├── .cursorrules              # Main rules file for Cursor AI
├── rules/                    # Organized rule files by category
│   ├── general/             # Cross-cutting concerns
│   ├── security/            # Security best practices
│   ├── testing/             # Testing guidelines
│   ├── documentation/       # Documentation standards
│   └── languages/           # Language-specific rules
└── README.md                # This file
```

## 🚀 Quick Start

### For Cursor Users
The `.cursorrules` file is automatically recognized by Cursor. Simply:
1. Clone this repository or copy `.cursorrules` to your project
2. Cursor will automatically apply these rules

### For Continue.dev Users
Rules are organized in the `rules/` directory:
1. Copy relevant rule files to `.continue/rules/` in your project
2. Continue.dev will apply them automatically

### For Other AI Assistants
Include relevant rule files in your project and reference them in your AI tool's configuration.

## 📚 Rule Categories

### General Best Practices
- **Agent Enablement**: Guidelines for AI assistants to navigate codebases effectively
- **Coding Standards**: Clean code principles, naming conventions, code organization
- **Error Handling**: Comprehensive error management strategies
- **Performance**: Optimization guidelines and performance considerations
- **Task Management**: Breaking down complex tasks, tracking progress

### Security
- Input validation and sanitization
- Authentication and authorization patterns
- Secrets management
- Dependency security
- Common vulnerability prevention (OWASP Top 10)

### Code Quality
- Clean code principles
- Code review readiness
- Refactoring patterns
- Type safety guidelines
- Linting and formatting standards

### Testing
- Unit testing best practices
- Integration testing strategies
- End-to-end testing guidelines
- Test-driven development (TDD)
- Test coverage expectations

### Documentation
- Code comments and documentation
- API documentation standards
- README best practices
- Changelog maintenance
- Architecture decision records (ADRs)

### Language-Specific
- TypeScript/JavaScript patterns
- Python best practices
- Backend development guidelines
- Frontend development standards

## 🔧 Customization

These rules are meant to be adapted to your project's needs:

1. **Fork or copy** this repository
2. **Modify** rules to match your team's conventions
3. **Add** project-specific guidelines
4. **Remove** rules that don't apply to your stack
5. **Extend** with framework-specific rules

## 💡 Key Principles

### 1. Context-Aware Development
AI agents should always understand the existing codebase before making changes. This includes:
- Reading existing implementations
- Understanding architectural patterns
- Following established conventions
- Adapting to project structure

### 2. Security First
Every code change should consider security implications:
- No hardcoded secrets
- Input validation
- Proper authentication/authorization
- Dependency management

### 3. Test-Driven Quality
Code should be testable and tested:
- Write tests for new features
- Maintain test coverage
- Test edge cases
- Ensure deterministic tests

### 4. Clear Communication
AI assistants should:
- Explain their reasoning
- Ask clarifying questions
- Acknowledge limitations
- Provide alternatives when applicable

### 5. Incremental Improvement
Favor incremental, reviewable changes over large rewrites:
- Atomic commits
- Focused pull requests
- Refactor with tests in place
- Document breaking changes

## 📖 Usage Examples

### Example 1: New Feature Development
When asking an AI to implement a new feature:
```
"Add user authentication with JWT tokens"
```

The AI will:
1. Explore existing auth patterns in the codebase
2. Implement secure password hashing
3. Use environment variables for secrets
4. Add appropriate error handling
5. Include tests for the auth flow
6. Document the API endpoints

### Example 2: Bug Fix
When asking for a bug fix:
```
"Fix the race condition in the order processing"
```

The AI will:
1. Read and understand the current implementation
2. Identify the root cause
3. Implement a thread-safe solution
4. Add tests to prevent regression
5. Document the fix in commit message

### Example 3: Refactoring
When requesting refactoring:
```
"Refactor the user service to follow clean architecture"
```

The AI will:
1. Ensure tests exist before refactoring
2. Make incremental changes
3. Maintain backward compatibility
4. Extract reusable components
5. Verify all tests pass after each step

## 🤝 Contributing

To improve these rules:

1. **Identify gaps** in current guidelines
2. **Propose additions** via pull requests
3. **Share experiences** with what works well
4. **Report issues** with problematic rules

## 📜 License

These rules are provided as-is for use in your projects. Adapt them freely to your needs.

## 🙏 Acknowledgments

Inspired by:
- [awesome-rules](https://github.com/continuedev/awesome-rules) by Continue.dev
- [amplified.dev](https://amplified.dev) standard
- Industry best practices from security, testing, and software engineering communities

## 📞 Support

For questions or suggestions:
- Open an issue in this repository
- Contribute improvements via pull requests
- Share your adapted rules with the community

---

**Remember**: These rules are living documents. Update them as your team learns and your project evolves. The best rules are the ones that actually get followed!
