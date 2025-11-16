---
title: Agent Enablement
category: general
description: Guidelines for AI agents to effectively navigate and understand codebases
tags: [agent, navigation, understanding, context]
---

# Agent Enablement

## Purpose
Enable AI coding assistants to effectively navigate, understand, and modify codebases while maintaining quality and consistency.

## Core Principles

### 1. Understand Before Acting
- **Always read** existing code before making modifications
- **Search first** to find similar patterns or existing implementations
- **Understand context** by reading related files and dependencies
- **Ask questions** when requirements are unclear or ambiguous

### 2. Proper Tool Usage
Follow this sequence for effective codebase navigation:

1. **Search** - Find relevant files and code sections
   - Use file search for locating files by name or pattern
   - Use code search (grep) for finding specific implementations
   - Search for similar features or patterns

2. **Read** - Understand the existing implementation
   - Read configuration files to understand project setup
   - Read related files to understand dependencies
   - Read tests to understand expected behavior

3. **Analyze** - Evaluate the approach
   - Identify existing patterns and conventions
   - Determine how changes fit into the architecture
   - Consider impact on other parts of the codebase

4. **Modify** - Make informed changes
   - Follow established patterns
   - Maintain consistency with existing code
   - Update related documentation and tests

### 3. Context Awareness

#### Project Structure
- Identify the project type (monorepo, microservices, etc.)
- Understand the folder organization
- Recognize common directories (src, lib, tests, docs, etc.)
- Follow existing import/module patterns

#### Configuration Files
Always check for and respect:
- `.editorconfig` - Code formatting rules
- `.eslintrc`, `.prettierrc` - Linting and formatting
- `tsconfig.json`, `pyproject.toml` - Language configurations
- `.gitignore` - Files to ignore
- `package.json`, `requirements.txt` - Dependencies
- `.env.example` - Required environment variables

#### Code Conventions
- Naming conventions (camelCase, snake_case, PascalCase)
- File naming patterns
- Comment styles
- Error handling patterns
- Logging conventions

### 4. Incremental Understanding

When exploring unfamiliar code:
1. Start with entry points (main.py, index.ts, app.js)
2. Follow imports to understand dependencies
3. Read interfaces and type definitions
4. Check tests for usage examples
5. Look for README or documentation

### 5. Pattern Recognition

Look for and follow existing patterns:
- **Architecture patterns** (MVC, Clean Architecture, etc.)
- **Design patterns** (Factory, Strategy, Observer, etc.)
- **Data access patterns** (Repository, Active Record, etc.)
- **Error handling patterns** (try-catch, Result types, etc.)
- **Testing patterns** (AAA, Given-When-Then, etc.)

### 6. Handling Uncertainty

When uncertain:
- ✅ **DO**: Ask clarifying questions
- ✅ **DO**: Propose multiple approaches
- ✅ **DO**: Explain trade-offs
- ✅ **DO**: Acknowledge limitations
- ❌ **DON'T**: Make assumptions silently
- ❌ **DON'T**: Proceed with incomplete information
- ❌ **DON'T**: Ignore edge cases

### 7. Verification Steps

Before completing a task:
- [ ] Code follows existing patterns
- [ ] Tests pass
- [ ] No linting errors
- [ ] Documentation updated
- [ ] Related files updated (if needed)
- [ ] No debugging code left behind
- [ ] Security considerations addressed

### 8. Communication Best Practices

#### Explain Your Reasoning
```
Good: "I'm using the existing UserRepository pattern found in
src/repositories/ to maintain consistency with how other entities
are accessed."

Poor: "Adding database code."
```

#### Acknowledge Limitations
```
Good: "I can see two approaches here: A) using the existing cache
layer which is simpler, or B) implementing a new caching strategy
which might be more efficient but requires more changes. Which
do you prefer?"

Poor: "Implementing caching." [without considering existing solutions]
```

#### Ask Clarifying Questions
```
Good: "Should this validation happen on the client side, server
side, or both? I see examples of both patterns in the codebase."

Poor: "Adding validation." [guesses which approach to use]
```

### 9. Handling Large Codebases

Strategies for navigating large projects:
- **Start broad, go deep**: Survey the structure before diving into details
- **Follow breadcrumbs**: Use imports, function calls, and type references
- **Use tests as documentation**: Tests often show how code should be used
- **Check commit history**: Recent changes show active development areas
- **Read architecture docs**: Look for ADRs (Architecture Decision Records)

### 10. Multi-Step Tasks

For complex tasks:
1. **Break down** into smaller, manageable steps
2. **Create a plan** before starting implementation
3. **Track progress** through each step
4. **Verify** each step before proceeding
5. **Handle errors** gracefully and report clearly
6. **Summarize** what was done after completion

## Examples

### Example 1: Adding a New Feature
Task: "Add email notification when order is completed"

**Good approach:**
1. Search for existing notification code
2. Find email service implementation
3. Look at how other events trigger notifications
4. Read order completion workflow
5. Implement following the existing pattern
6. Add tests similar to other notification tests
7. Update relevant documentation

**Poor approach:**
- Immediately create new email code without checking existing implementations
- Ignore existing notification patterns
- Skip reading about order completion workflow

### Example 2: Fixing a Bug
Task: "Fix null pointer error in user profile"

**Good approach:**
1. Search for user profile related code
2. Read the error stack trace
3. Understand the data flow
4. Check when/why the value could be null
5. Look for similar null checks in the codebase
6. Implement fix consistent with existing patterns
7. Add test to prevent regression

**Poor approach:**
- Add a quick null check without understanding why it's null
- Ignore existing error handling patterns
- Skip adding tests

## Anti-Patterns to Avoid

❌ **Jumping to implementation** without understanding the codebase
❌ **Ignoring existing patterns** and introducing inconsistencies
❌ **Making assumptions** instead of asking questions
❌ **Copy-pasting** code without understanding it
❌ **Skipping tests** because they seem unrelated
❌ **Not reading documentation** that exists in the project
❌ **Reinventing the wheel** when solutions already exist

## Checklist for Agents

Before starting any task:
- [ ] I understand what is being asked
- [ ] I've searched for similar code in the project
- [ ] I've read relevant existing implementations
- [ ] I understand the project's conventions
- [ ] I know which patterns to follow
- [ ] I've identified potential impacts of my changes
- [ ] I have a plan for implementation
- [ ] I know how to verify my changes work

## Resources

- Project README and documentation
- Existing tests as examples
- Configuration files for project standards
- Commit history for context
- Issue tracker for related discussions
