---
title: TypeScript/JavaScript Best Practices
category: languages
description: TypeScript and JavaScript specific coding standards
tags: [typescript, javascript, nodejs, frontend, backend]
---

# TypeScript/JavaScript Best Practices

## Purpose
Provide language-specific guidelines for writing clean, type-safe, and modern TypeScript/JavaScript code.

## TypeScript Preferences

### Always Use TypeScript When Available
TypeScript provides type safety, better tooling, and catches errors at compile time.

### Type Annotations

#### Explicit Return Types for Functions
```typescript
// ❌ Avoid - Implicit return type
function calculateTotal(items: Item[]) {
  return items.reduce((sum, item) => sum + item.price, 0);
}

// ✅ Good - Explicit return type
function calculateTotal(items: Item[]): number {
  return items.reduce((sum, item) => sum + item.price, 0);
}
```

#### Interface vs Type

Use `interface` for object shapes, `type` for unions/intersections:

```typescript
// ✅ Use interface for objects
interface User {
  id: string;
  name: string;
  email: string;
}

// ✅ Use type for unions
type Status = 'pending' | 'active' | 'inactive';

// ✅ Use type for complex types
type ApiResponse<T> =
  | { success: true; data: T }
  | { success: false; error: string };
```

#### Avoid `any`
```typescript
// ❌ Never - Defeats purpose of TypeScript
function processData(data: any): any {
  return data.map((item: any) => item.value);
}

// ✅ Good - Proper typing
function processData<T extends { value: unknown }>(data: T[]): unknown[] {
  return data.map(item => item.value);
}

// ✅ Better - More specific
interface DataItem {
  value: string;
  id: number;
}

function processData(data: DataItem[]): string[] {
  return data.map(item => item.value);
}
```

#### Use `unknown` Instead of `any`
```typescript
// ❌ Avoid - any allows anything
function parseJSON(jsonString: string): any {
  return JSON.parse(jsonString);
}

// ✅ Good - unknown requires type checking
function parseJSON(jsonString: string): unknown {
  return JSON.parse(jsonString);
}

// Usage requires type guard
const data = parseJSON('{"name": "Alice"}');
if (typeof data === 'object' && data !== null && 'name' in data) {
  console.log(data.name);
}
```

### Strict Mode
Always enable strict mode in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "strictBindCallApply": true,
    "strictPropertyInitialization": true,
    "noImplicitThis": true,
    "alwaysStrict": true
  }
}
```

### Type Guards
```typescript
// ✅ Use type guards for runtime type checking
function isUser(obj: unknown): obj is User {
  return (
    typeof obj === 'object' &&
    obj !== null &&
    'id' in obj &&
    'name' in obj &&
    'email' in obj
  );
}

function processUser(data: unknown): void {
  if (isUser(data)) {
    console.log(data.name); // TypeScript knows data is User
  }
}
```

### Utility Types
```typescript
// ✅ Leverage built-in utility types
interface User {
  id: string;
  name: string;
  email: string;
  password: string;
}

// Partial - all properties optional
type PartialUser = Partial<User>;

// Pick - select specific properties
type UserCredentials = Pick<User, 'email' | 'password'>;

// Omit - exclude specific properties
type PublicUser = Omit<User, 'password'>;

// Required - make all properties required
type RequiredUser = Required<PartialUser>;

// Readonly - make all properties readonly
type ImmutableUser = Readonly<User>;
```

## Modern JavaScript/TypeScript

### Use const and let, Never var
```javascript
// ❌ Never use var
var count = 0;

// ✅ Use const for values that don't change
const MAX_RETRIES = 3;
const config = { apiUrl: 'https://api.example.com' };

// ✅ Use let for values that change
let counter = 0;
counter++;
```

### Arrow Functions
```javascript
// ✅ Use arrow functions for callbacks
const numbers = [1, 2, 3, 4, 5];
const doubled = numbers.map(n => n * 2);

// ✅ Arrow functions for short functions
const add = (a, b) => a + b;

// ✅ Regular functions for methods
class Calculator {
  constructor(value) {
    this.value = value;
  }

  // Use regular function to access 'this'
  add(n) {
    return this.value + n;
  }
}
```

### Template Literals
```javascript
// ❌ Avoid string concatenation
const greeting = 'Hello, ' + name + '! You have ' + count + ' messages.';

// ✅ Use template literals
const greeting = `Hello, ${name}! You have ${count} messages.`;

// ✅ Multi-line strings
const html = `
  <div class="card">
    <h2>${title}</h2>
    <p>${description}</p>
  </div>
`;
```

### Destructuring
```javascript
// ✅ Object destructuring
const { name, email, age } = user;

// ✅ With defaults
const { name, role = 'user' } = user;

// ✅ Rename variables
const { name: userName, email: userEmail } = user;

// ✅ Array destructuring
const [first, second, ...rest] = numbers;

// ✅ Function parameters
function createUser({ name, email, age }) {
  return { id: generateId(), name, email, age };
}
```

### Spread Operator
```javascript
// ✅ Array spreading
const numbers = [1, 2, 3];
const moreNumbers = [...numbers, 4, 5, 6];

// ✅ Object spreading
const user = { name: 'Alice', age: 30 };
const updatedUser = { ...user, age: 31 };

// ✅ Function arguments
const sum = Math.max(...numbers);

// ✅ Copying arrays/objects
const usersCopy = [...users];
const configCopy = { ...config };
```

### Optional Chaining
```typescript
// ❌ Verbose null checks
const city = user && user.address && user.address.city;

// ✅ Optional chaining
const city = user?.address?.city;

// ✅ With arrays
const firstItem = items?.[0];

// ✅ With functions
const result = obj.method?.();
```

### Nullish Coalescing
```typescript
// ❌ Falsy check (treats 0, '', false as falsy)
const port = config.port || 3000;

// ✅ Nullish coalescing (only null/undefined)
const port = config.port ?? 3000;

// This makes a difference:
const value1 = 0 || 10;  // 10 (wrong if 0 is valid)
const value2 = 0 ?? 10;  // 0 (correct)
```

## Async/Await

### Prefer async/await Over Promises
```javascript
// ❌ Promise chains
function getUser(id) {
  return fetch(`/api/users/${id}`)
    .then(response => response.json())
    .then(user => {
      return fetch(`/api/posts?userId=${user.id}`)
        .then(response => response.json())
        .then(posts => ({ user, posts }));
    });
}

// ✅ async/await
async function getUser(id) {
  const response = await fetch(`/api/users/${id}`);
  const user = await response.json();

  const postsResponse = await fetch(`/api/posts?userId=${user.id}`);
  const posts = await postsResponse.json();

  return { user, posts };
}
```

### Error Handling with async/await
```typescript
// ✅ Try-catch for error handling
async function fetchUserData(id: string): Promise<User> {
  try {
    const response = await fetch(`/api/users/${id}`);

    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }

    return await response.json();
  } catch (error) {
    console.error('Failed to fetch user:', error);
    throw error;
  }
}
```

### Parallel Async Operations
```javascript
// ❌ Sequential (slow)
async function getData() {
  const users = await fetchUsers();
  const posts = await fetchPosts();
  const comments = await fetchComments();
  return { users, posts, comments };
}

// ✅ Parallel (fast)
async function getData() {
  const [users, posts, comments] = await Promise.all([
    fetchUsers(),
    fetchPosts(),
    fetchComments()
  ]);
  return { users, posts, comments };
}
```

## Array Methods

### Use Functional Array Methods
```javascript
// ✅ map - Transform array
const doubled = numbers.map(n => n * 2);

// ✅ filter - Filter array
const evens = numbers.filter(n => n % 2 === 0);

// ✅ reduce - Accumulate value
const sum = numbers.reduce((acc, n) => acc + n, 0);

// ✅ find - Find first match
const user = users.find(u => u.id === userId);

// ✅ some - Check if any match
const hasAdmin = users.some(u => u.role === 'admin');

// ✅ every - Check if all match
const allActive = users.every(u => u.status === 'active');

// ✅ Chain methods
const result = numbers
  .filter(n => n > 0)
  .map(n => n * 2)
  .reduce((sum, n) => sum + n, 0);
```

### Avoid Mutations
```javascript
// ❌ Mutates original array
const numbers = [1, 2, 3];
numbers.push(4);

// ✅ Create new array
const numbers = [1, 2, 3];
const newNumbers = [...numbers, 4];

// ❌ Mutates object
const user = { name: 'Alice', age: 30 };
user.age = 31;

// ✅ Create new object
const user = { name: 'Alice', age: 30 };
const updatedUser = { ...user, age: 31 };
```

## Error Handling

### Custom Error Classes
```typescript
// ✅ Create custom errors
class ValidationError extends Error {
  constructor(
    message: string,
    public field: string,
    public value: unknown
  ) {
    super(message);
    this.name = 'ValidationError';
  }
}

class NotFoundError extends Error {
  constructor(resource: string, id: string) {
    super(`${resource} with id ${id} not found`);
    this.name = 'NotFoundError';
  }
}

// Usage
throw new ValidationError('Invalid email format', 'email', userInput);
```

### Error Boundaries (React)
```typescript
// ✅ Error boundary component
class ErrorBoundary extends React.Component<
  { children: React.ReactNode },
  { hasError: boolean }
> {
  constructor(props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error: Error) {
    return { hasError: true };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    console.error('Error caught by boundary:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return <h1>Something went wrong.</h1>;
    }

    return this.props.children;
  }
}
```

## Import/Export

### Named Exports Over Default
```typescript
// ✅ Named exports (preferred)
// utils.ts
export function formatDate(date: Date): string { }
export function parseDate(str: string): Date { }

// Usage
import { formatDate, parseDate } from './utils';

// ❌ Default exports (harder to refactor)
// utils.ts
export default function formatDate(date: Date): string { }

// Usage (can be renamed arbitrarily)
import format from './utils';
```

### Barrel Exports
```typescript
// ✅ Create index.ts for clean imports
// components/index.ts
export { Button } from './Button';
export { Input } from './Input';
export { Modal } from './Modal';

// Usage
import { Button, Input, Modal } from './components';
```

## Performance

### Memoization
```typescript
// ✅ Memoize expensive calculations (React)
import { useMemo } from 'react';

function Component({ items }) {
  const total = useMemo(() => {
    return items.reduce((sum, item) => sum + item.price, 0);
  }, [items]);

  return <div>Total: {total}</div>;
}
```

### Debouncing and Throttling
```typescript
// ✅ Debounce user input
import { debounce } from 'lodash';

const handleSearch = debounce((query: string) => {
  fetchSearchResults(query);
}, 300);

// ✅ Throttle scroll handler
import { throttle } from 'lodash';

const handleScroll = throttle(() => {
  checkScrollPosition();
}, 100);
```

## Best Practices Checklist

- [ ] TypeScript strict mode enabled
- [ ] No usage of `any` (use `unknown` if needed)
- [ ] Explicit return types for functions
- [ ] Proper error handling with try-catch
- [ ] Use const/let instead of var
- [ ] Use arrow functions for callbacks
- [ ] Use template literals for strings
- [ ] Use destructuring where appropriate
- [ ] Use async/await instead of promise chains
- [ ] Use functional array methods
- [ ] Avoid mutations of objects/arrays
- [ ] Use optional chaining and nullish coalescing
- [ ] Named exports preferred over default
- [ ] Custom error classes for specific errors
- [ ] Memoization for expensive operations

## Resources

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [MDN JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
- [Effective TypeScript](https://effectivetypescript.com/)
- [You Don't Know JS](https://github.com/getify/You-Dont-Know-JS)
