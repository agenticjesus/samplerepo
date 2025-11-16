---
title: Coding Standards
category: general
description: Universal coding standards for clean, maintainable code
tags: [clean-code, standards, quality, readability]
---

# Coding Standards

## Purpose
Establish consistent coding standards that produce clean, maintainable, and readable code across all projects.

## Core Principles

### 1. Readability First
Code is read far more often than it is written. Optimize for readability:
- Use clear, descriptive names
- Keep functions and methods short and focused
- Write self-documenting code
- Add comments only when necessary to explain "why", not "what"

### 2. Consistency
- Follow existing code style in the project
- Use consistent naming conventions
- Apply patterns uniformly
- Maintain consistent file organization

### 3. Simplicity
- Choose the simplest solution that works
- Avoid premature optimization
- Prefer composition over inheritance
- Keep cyclomatic complexity low
- Follow YAGNI (You Aren't Gonna Need It)

## Naming Conventions

### Variables and Functions

#### Be Descriptive
```javascript
// ❌ Bad
let d; // What is d?
let arr;
function proc() {}

// ✅ Good
let daysSinceLastLogin;
let activeUsers;
function processPayment() {}
```

#### Use Pronounceable Names
```python
# ❌ Bad
usrCrtTs = datetime.now()  # Hard to pronounce and understand

# ✅ Good
user_creation_timestamp = datetime.now()
```

#### Avoid Encodings and Prefixes
```typescript
// ❌ Bad
let strFirstName: string;
let iCounter: number;
let m_description: string;  // Hungarian notation

// ✅ Good
let firstName: string;
let counter: number;
let description: string;
```

#### Use Meaningful Distinctions
```java
// ❌ Bad - Too similar
class ProductData {}
class ProductInfo {}

// ✅ Good - Clear distinction
class Product {}
class ProductStatistics {}
```

### Constants
Use SCREAMING_SNAKE_CASE for true constants:
```javascript
const MAX_RETRIES = 3;
const API_TIMEOUT_MS = 5000;
const DEFAULT_PAGE_SIZE = 20;
```

### Classes and Types
Use PascalCase for classes, interfaces, and types:
```typescript
class UserAccount {}
interface PaymentProcessor {}
type RequestHandler = (req: Request) => Response;
```

### Booleans
Prefix with is/has/can/should:
```javascript
let isActive = true;
let hasPermission = false;
let canEdit = checkPermissions(user);
let shouldRetry = attempts < MAX_RETRIES;
```

## Function Design

### Single Responsibility
Each function should do one thing well:

```python
# ❌ Bad - Does too many things
def process_user(user_data):
    # Validates
    if not user_data.get('email'):
        raise ValueError('Email required')

    # Saves to database
    db.save(user_data)

    # Sends email
    send_welcome_email(user_data['email'])

    # Logs
    logger.info(f"Processed {user_data['email']}")

# ✅ Good - Separate concerns
def validate_user_data(user_data):
    if not user_data.get('email'):
        raise ValueError('Email required')

def save_user(user_data):
    db.save(user_data)

def send_welcome_email(email):
    # Email logic

def process_user(user_data):
    validate_user_data(user_data)
    save_user(user_data)
    send_welcome_email(user_data['email'])
    logger.info(f"Processed user {user_data['email']}")
```

### Keep Functions Small
Aim for functions that fit on one screen (typically < 20-30 lines):

```typescript
// ❌ Bad - Too long
function processOrder(order: Order): void {
  // 100+ lines of validation, calculation, database operations,
  // email sending, logging, etc.
}

// ✅ Good - Broken into focused functions
function processOrder(order: Order): void {
  validateOrder(order);
  const total = calculateOrderTotal(order);
  const savedOrder = saveOrder(order, total);
  sendOrderConfirmation(savedOrder);
  logOrderProcessed(savedOrder);
}
```

### Limit Function Arguments
Prefer 0-3 arguments. Use objects for more:

```javascript
// ❌ Bad - Too many arguments
function createUser(name, email, age, address, phone, role, status) {
  // ...
}

// ✅ Good - Use an object
function createUser(userData) {
  const { name, email, age, address, phone, role, status } = userData;
  // ...
}

// Or with TypeScript
interface UserData {
  name: string;
  email: string;
  age: number;
  address: string;
  phone: string;
  role: string;
  status: string;
}

function createUser(userData: UserData): User {
  // ...
}
```

### Avoid Side Effects
Functions should be predictable:

```python
# ❌ Bad - Hidden side effect
def calculate_total(items):
    total = sum(item.price for item in items)
    db.save_total(total)  # Unexpected side effect!
    return total

# ✅ Good - Pure function
def calculate_total(items):
    return sum(item.price for item in items)

# Separate the side effect
def save_order_total(items):
    total = calculate_total(items)
    db.save_total(total)
    return total
```

## Code Organization

### File Structure
```
src/
├── components/        # UI components
├── services/         # Business logic
├── utils/            # Utility functions
├── types/            # Type definitions
├── constants/        # Constants and enums
└── tests/            # Test files
```

### Imports Organization
Group and order imports logically:

```typescript
// 1. External dependencies
import React from 'react';
import { useState, useEffect } from 'react';

// 2. Internal absolute imports
import { apiClient } from '@/services/api';
import { UserType } from '@/types/user';

// 3. Relative imports
import { Button } from '../components/Button';
import { formatDate } from './utils';

// 4. Assets and styles
import './styles.css';
```

### Class Organization
Organize class members logically:

```typescript
class UserService {
  // 1. Static properties
  private static instance: UserService;

  // 2. Instance properties
  private cache: Map<string, User>;
  private apiClient: ApiClient;

  // 3. Constructor
  constructor(apiClient: ApiClient) {
    this.apiClient = apiClient;
    this.cache = new Map();
  }

  // 4. Static methods
  static getInstance(): UserService {
    if (!UserService.instance) {
      UserService.instance = new UserService(new ApiClient());
    }
    return UserService.instance;
  }

  // 5. Public methods
  async getUser(id: string): Promise<User> {
    // ...
  }

  // 6. Private methods
  private invalidateCache(id: string): void {
    // ...
  }
}
```

## Comments and Documentation

### When to Comment

✅ **DO comment:**
- Complex algorithms that aren't immediately obvious
- Business logic that requires domain knowledge
- Workarounds for bugs or limitations
- Public APIs and interfaces
- Non-obvious optimizations

❌ **DON'T comment:**
- Obvious code
- Redundant information
- Code that can be made self-explanatory
- To compensate for bad naming

### Good vs Bad Comments

```javascript
// ❌ Bad - States the obvious
// Increment i
i++;

// Declare user variable
let user;

// ✅ Good - Explains why
// Retry up to 3 times to handle transient network errors
const MAX_RETRIES = 3;

// We use a WeakMap here instead of Map to allow garbage collection
// of components when they're removed from the DOM
const componentCache = new WeakMap();
```

### Documentation Comments

Use doc comments for public APIs:

```typescript
/**
 * Processes a payment transaction with the payment provider.
 *
 * @param amount - The payment amount in cents
 * @param currency - ISO 4217 currency code (e.g., 'USD')
 * @param paymentMethod - The payment method to charge
 * @returns A promise resolving to the transaction result
 * @throws {PaymentError} If the payment fails
 *
 * @example
 * ```typescript
 * const result = await processPayment(1000, 'USD', paymentMethod);
 * console.log(result.transactionId);
 * ```
 */
async function processPayment(
  amount: number,
  currency: string,
  paymentMethod: PaymentMethod
): Promise<TransactionResult> {
  // Implementation
}
```

## DRY Principle (Don't Repeat Yourself)

### Extract Common Logic

```javascript
// ❌ Bad - Repeated logic
function getUserFullName(user) {
  return `${user.firstName} ${user.lastName}`;
}

function displayUserName(user) {
  console.log(`${user.firstName} ${user.lastName}`);
}

function saveUserName(user) {
  db.save(`${user.firstName} ${user.lastName}`);
}

// ✅ Good - Extract to utility
function getFullName(user) {
  return `${user.firstName} ${user.lastName}`;
}

function displayUserName(user) {
  console.log(getFullName(user));
}

function saveUserName(user) {
  db.save(getFullName(user));
}
```

## Error Handling

### Be Specific with Errors

```python
# ❌ Bad - Generic error
def divide(a, b):
    try:
        return a / b
    except:  # Too broad!
        return None

# ✅ Good - Specific error handling
def divide(a, b):
    try:
        return a / b
    except ZeroDivisionError:
        raise ValueError(f"Cannot divide {a} by zero")
    except TypeError:
        raise ValueError(f"Invalid types: {type(a)}, {type(b)}")
```

### Fail Fast

```typescript
// ❌ Bad - Validates late
function processOrder(order: Order): void {
  const items = order.items;
  const total = calculateTotal(items);
  const tax = calculateTax(total);

  if (!order.customerId) {  // Too late!
    throw new Error('Customer ID required');
  }
  // ...
}

// ✅ Good - Validate early
function processOrder(order: Order): void {
  if (!order.customerId) {
    throw new Error('Customer ID required');
  }

  const items = order.items;
  const total = calculateTotal(items);
  const tax = calculateTax(total);
  // ...
}
```

## Code Formatting

### Indentation
- Use consistent indentation (2 or 4 spaces, never tabs mixed with spaces)
- Configure your editor to match project settings

### Line Length
- Keep lines under 80-120 characters
- Break long lines logically

```javascript
// ✅ Good line breaking
const user = await database
  .select('*')
  .from('users')
  .where('id', userId)
  .first();

// ✅ Good parameter breaking
function createOrder(
  customerId: string,
  items: Item[],
  shippingAddress: Address,
  billingAddress: Address
): Order {
  // ...
}
```

### Whitespace
Use whitespace to improve readability:

```javascript
// ❌ Bad - Cramped
function calculate(x,y){return x+y*2;}

// ✅ Good - Breathable
function calculate(x, y) {
  return x + y * 2;
}
```

## Best Practices Checklist

- [ ] Names are clear and descriptive
- [ ] Functions are small and focused
- [ ] Code follows DRY principle
- [ ] Error handling is specific and helpful
- [ ] Comments explain "why", not "what"
- [ ] Code is properly formatted
- [ ] Public APIs are documented
- [ ] Complexity is minimized
- [ ] Patterns are consistent with project
- [ ] Imports are organized
- [ ] No dead code or commented-out code
- [ ] No debugging statements (console.log, print, etc.)
