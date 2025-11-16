---
title: Documentation Standards
category: documentation
description: Guidelines for clear, maintainable documentation
tags: [documentation, comments, readme, api-docs, code-comments]
---

# Documentation Standards

## Purpose
Ensure code and projects are well-documented, making them easy to understand, use, and maintain.

## Core Principles

### 1. Write for Your Audience
- **Code comments**: For developers reading the code
- **API docs**: For developers using your API
- **README**: For developers setting up the project
- **User guides**: For end users

### 2. Keep Documentation Close to Code
- Document code where it lives
- Update docs when code changes
- Automate documentation generation where possible

### 3. Show, Don't Just Tell
- Include examples
- Provide code snippets
- Use diagrams for complex concepts

## README Standards

### Essential README Sections

```markdown
# Project Name

Brief one-paragraph description of what the project does.

## Features

- Key feature 1
- Key feature 2
- Key feature 3

## Prerequisites

- Node.js 18+
- PostgreSQL 14+
- Redis (optional, for caching)

## Installation

\`\`\`bash
# Clone the repository
git clone https://github.com/username/project.git
cd project

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Edit .env with your values

# Run migrations
npm run migrate

# Start the development server
npm run dev
\`\`\`

## Usage

Basic usage example:

\`\`\`javascript
import { ProjectName } from 'project-name';

const instance = new ProjectName({
  apiKey: process.env.API_KEY
});

const result = await instance.doSomething();
console.log(result);
\`\`\`

## Configuration

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `API_KEY` | API key for service | - | Yes |
| `PORT` | Server port | 3000 | No |
| `NODE_ENV` | Environment | development | No |

## API Documentation

See [API.md](./API.md) for detailed API documentation.

## Testing

\`\`\`bash
# Run all tests
npm test

# Run with coverage
npm run test:coverage

# Run specific test file
npm test -- user.test.js
\`\`\`

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for contribution guidelines.

## License

MIT License - see [LICENSE](./LICENSE) for details.

## Support

- Documentation: https://docs.example.com
- Issues: https://github.com/username/project/issues
- Email: support@example.com
```

### ✅ Good README Practices

```markdown
<!-- Clear, specific title -->
# User Authentication Service

<!-- Badges for quick info -->
![Build Status](https://img.shields.io/github/workflow/status/...)
![Coverage](https://img.shields.io/codecov/c/...)
![Version](https://img.shields.io/npm/v/...)

<!-- Concise description -->
A lightweight, secure authentication service supporting JWT, OAuth2, and session-based auth.

<!-- Quick start -->
## Quick Start

\`\`\`bash
npm install auth-service
\`\`\`

\`\`\`javascript
const auth = require('auth-service');

auth.login('user@example.com', 'password')
  .then(token => console.log('Logged in:', token))
  .catch(err => console.error('Login failed:', err));
\`\`\`

<!-- Visual examples -->
## Example

![Login Flow Diagram](./docs/login-flow.png)
```

### ❌ Poor README Practices

```markdown
# Project

This is my project.

## Install

Install it.

## Run

Run it.
```

## Code Comments

### When to Comment

✅ **DO comment:**
```javascript
// Using binary search because the array is always sorted by timestamp
// This reduces complexity from O(n) to O(log n)
function findEventByTimestamp(events, timestamp) {
  // Binary search implementation
}

// HACK: API sometimes returns null instead of empty array
// Remove this check when API v2 is deployed (ticket: PROJ-123)
const items = response.items || [];

// The regex pattern matches ISO 8601 dates including timezone
// Examples: 2024-01-15T10:30:00Z, 2024-01-15T10:30:00+05:30
const ISO_DATE_PATTERN = /^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}(?:\.\d{3})?(?:Z|[+-]\d{2}:\d{2})$/;
```

❌ **DON'T comment:**
```javascript
// Increment i
i++;

// Get user by ID
function getUserById(id) {
  return db.users.find(id);
}

// Set the name
user.name = newName;
```

### Comment Patterns

#### TODO Comments
```typescript
// TODO: Add validation for phone number format
// TODO(alice): Refactor this to use the new API client
// TODO: [PROJ-456] Implement retry logic with exponential backoff
```

#### FIXME Comments
```python
# FIXME: This breaks when user has no email address
# FIXME: Race condition when multiple requests update same record
```

#### NOTE/WARNING Comments
```javascript
// NOTE: This function is called from multiple threads
// WARNING: Modifying this constant will affect all legacy users
// IMPORTANT: Keep this in sync with backend validation
```

## API Documentation

### Document Public APIs

```typescript
/**
 * Processes a payment transaction.
 *
 * This method validates the payment details, communicates with the payment
 * gateway, and updates the transaction record. It handles retries for
 * transient failures.
 *
 * @param amount - The payment amount in cents (e.g., 1000 for $10.00)
 * @param currency - ISO 4217 currency code (e.g., 'USD', 'EUR')
 * @param paymentMethod - The payment method to charge
 * @param options - Optional configuration
 * @param options.idempotencyKey - Key to prevent duplicate charges
 * @param options.metadata - Additional metadata to attach to the transaction
 *
 * @returns A promise that resolves to the transaction result
 *
 * @throws {ValidationError} If payment details are invalid
 * @throws {PaymentError} If the payment is declined or fails
 * @throws {NetworkError} If communication with the gateway fails after retries
 *
 * @example
 * Basic usage:
 * ```typescript
 * const result = await processPayment(1000, 'USD', paymentMethod);
 * console.log('Transaction ID:', result.transactionId);
 * ```
 *
 * @example
 * With options:
 * ```typescript
 * const result = await processPayment(1000, 'USD', paymentMethod, {
 *   idempotencyKey: 'order-123',
 *   metadata: { orderId: '123', customerId: '456' }
 * });
 * ```
 *
 * @see {@link https://docs.example.com/payments | Payment Documentation}
 */
async function processPayment(
  amount: number,
  currency: string,
  paymentMethod: PaymentMethod,
  options?: PaymentOptions
): Promise<TransactionResult> {
  // Implementation
}
```

### REST API Documentation

```yaml
# OpenAPI/Swagger example
paths:
  /users/{userId}:
    get:
      summary: Get user by ID
      description: |
        Retrieves a user's profile information by their unique ID.
        Requires authentication.
      parameters:
        - name: userId
          in: path
          required: true
          description: The unique identifier of the user
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: User found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
              example:
                id: "123e4567-e89b-12d3-a456-426614174000"
                name: "Alice Johnson"
                email: "alice@example.com"
                createdAt: "2024-01-15T10:30:00Z"
        '404':
          description: User not found
        '401':
          description: Unauthorized - authentication required
```

## Changelog

### Keep a Changelog

Follow the [Keep a Changelog](https://keepachangelog.com/) format:

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- New feature for exporting reports to PDF

### Changed
- Improved performance of user search by 40%

### Fixed
- Fixed bug where dates were displayed in wrong timezone

## [1.2.0] - 2024-01-15

### Added
- OAuth2 authentication support
- Rate limiting for API endpoints
- Audit logging for admin actions

### Changed
- Updated dependencies to latest versions
- Migrated from REST to GraphQL for user queries

### Deprecated
- `/api/v1/users` endpoint (use `/api/v2/users` instead)

### Removed
- Support for Node.js 14 (EOL)

### Fixed
- Fixed race condition in payment processing
- Resolved memory leak in background job processor

### Security
- Fixed SQL injection vulnerability in search (CVE-2024-1234)
- Updated crypto library to address timing attack

## [1.1.0] - 2023-12-01

...
```

## Architecture Documentation

### Document Key Decisions

Use Architecture Decision Records (ADRs):

```markdown
# ADR 001: Use PostgreSQL for Primary Database

## Status
Accepted

## Context
We need to choose a database for our application. Requirements:
- ACID compliance for financial transactions
- Complex queries with joins
- Strong consistency
- JSON support for flexible data

Options considered:
1. PostgreSQL
2. MongoDB
3. MySQL

## Decision
We will use PostgreSQL as our primary database.

## Consequences

### Positive
- ACID compliance ensures data integrity
- Excellent support for complex queries and JSON
- Strong ecosystem and community
- Proven scalability for our use case

### Negative
- Learning curve for team members familiar only with NoSQL
- Requires careful schema design
- Need to set up replication for high availability

### Neutral
- Will use connection pooling (e.g., pgBouncer)
- Plan to use read replicas for scaling reads
```

### System Architecture Diagrams

```markdown
## System Architecture

```
┌─────────────┐
│   Client    │
└──────┬──────┘
       │
       ▼
┌─────────────┐      ┌─────────────┐
│  API Gateway│─────▶│  Auth Service│
└──────┬──────┘      └─────────────┘
       │
       ├────────────┐
       ▼            ▼
┌─────────────┐  ┌─────────────┐
│User Service │  │Order Service│
└──────┬──────┘  └──────┬──────┘
       │                │
       └────────┬───────┘
                ▼
         ┌─────────────┐
         │  PostgreSQL │
         └─────────────┘
```

## Inline Documentation

### Function/Method Documentation

```python
def calculate_shipping_cost(
    weight_kg: float,
    distance_km: float,
    is_express: bool = False
) -> float:
    """
    Calculate shipping cost based on weight, distance, and service level.

    Uses a tiered pricing model:
    - Base rate: $5
    - Weight: $2 per kg
    - Distance: $0.50 per km over 100km
    - Express: 50% surcharge

    Args:
        weight_kg: Package weight in kilograms
        distance_km: Shipping distance in kilometers
        is_express: Whether to use express shipping

    Returns:
        Total shipping cost in dollars

    Raises:
        ValueError: If weight or distance is negative

    Examples:
        >>> calculate_shipping_cost(2.5, 150, False)
        35.0

        >>> calculate_shipping_cost(1.0, 50, True)
        10.5
    """
    if weight_kg < 0 or distance_km < 0:
        raise ValueError("Weight and distance must be non-negative")

    base_cost = 5.0
    weight_cost = weight_kg * 2.0
    distance_cost = max(0, (distance_km - 100) * 0.5)

    total = base_cost + weight_cost + distance_cost

    if is_express:
        total *= 1.5

    return total
```

### Class Documentation

```typescript
/**
 * Manages user sessions with automatic expiration and renewal.
 *
 * This class provides session management with the following features:
 * - Automatic session expiration after 1 hour of inactivity
 * - Optional "remember me" for 30-day sessions
 * - Secure session token generation
 * - Protection against session fixation attacks
 *
 * @example
 * ```typescript
 * const sessionManager = new SessionManager({
 *   store: redisStore,
 *   expiryMinutes: 60
 * });
 *
 * const session = await sessionManager.create(userId, { rememberMe: true });
 * const user = await sessionManager.verify(session.token);
 * await sessionManager.destroy(session.token);
 * ```
 */
class SessionManager {
  // ...
}
```

## Documentation Checklist

- [ ] README includes all essential sections
- [ ] Installation instructions are clear and tested
- [ ] Code examples are provided and work
- [ ] API documentation is complete for public methods
- [ ] Complex logic has explanatory comments
- [ ] Architecture decisions are documented (ADRs)
- [ ] Changelog is updated with changes
- [ ] Breaking changes are clearly marked
- [ ] Configuration options are documented
- [ ] Error messages are helpful
- [ ] Links to external docs are valid
- [ ] Diagrams are included for complex systems

## Resources

- [Write the Docs](https://www.writethedocs.org/)
- [Keep a Changelog](https://keepachangelog.com/)
- [Semantic Versioning](https://semver.org/)
- [JSDoc](https://jsdoc.app/)
- [Sphinx (Python)](https://www.sphinx-doc.org/)
- [OpenAPI Specification](https://swagger.io/specification/)
