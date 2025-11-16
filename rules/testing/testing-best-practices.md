---
title: Testing Best Practices
category: testing
description: Comprehensive testing guidelines for reliable, maintainable tests
tags: [testing, unit-tests, integration-tests, e2e, tdd, quality]
---

# Testing Best Practices

## Purpose
Ensure code is thoroughly tested with maintainable, reliable tests that provide confidence in the system.

## Testing Pyramid

```
        /\
       /  \      E2E Tests (Few)
      /____\     - Test complete user flows
     /      \    - Slow, expensive
    /________\   Integration Tests (Some)
   /          \  - Test component interactions
  /____________\ Unit Tests (Many)
                 - Test individual functions
                 - Fast, isolated
```

## Core Testing Principles

### 1. Write Tests First (TDD)
When possible, write tests before implementation:
1. **Red** - Write a failing test
2. **Green** - Write minimal code to pass
3. **Refactor** - Improve code while keeping tests green

### 2. AAA Pattern
Structure tests with Arrange-Act-Assert:

```javascript
// ✅ Clear AAA structure
test('calculates total with tax', () => {
  // Arrange
  const items = [
    { price: 10, quantity: 2 },
    { price: 5, quantity: 1 }
  ];
  const taxRate = 0.1;

  // Act
  const total = calculateTotal(items, taxRate);

  // Assert
  expect(total).toBe(27.5); // (10*2 + 5*1) * 1.1 = 27.5
});
```

### 3. Test Behavior, Not Implementation
Test what the code does, not how it does it:

```javascript
// ❌ Bad - Tests implementation details
test('uses quicksort algorithm', () => {
  const spy = jest.spyOn(sorter, 'quicksort');
  sorter.sort([3, 1, 2]);
  expect(spy).toHaveBeenCalled();
});

// ✅ Good - Tests behavior
test('sorts array in ascending order', () => {
  const result = sorter.sort([3, 1, 2]);
  expect(result).toEqual([1, 2, 3]);
});
```

### 4. Keep Tests Independent
Each test should run independently of others:

```python
# ❌ Bad - Tests depend on each other
def test_create_user():
    global user_id
    user_id = create_user('Alice')
    assert user_id is not None

def test_get_user():
    user = get_user(user_id)  # Depends on previous test!
    assert user.name == 'Alice'

# ✅ Good - Independent tests
def test_create_user():
    user_id = create_user('Alice')
    assert user_id is not None

def test_get_user():
    user_id = create_user('Bob')  # Create own test data
    user = get_user(user_id)
    assert user.name == 'Bob'
```

### 5. Tests Should Be Fast
- Unit tests should run in milliseconds
- Use mocks to avoid slow operations (DB, network, file I/O)
- Run slow tests separately from fast unit tests

## Unit Testing

### Test One Thing
```typescript
// ❌ Bad - Tests multiple things
test('user validation', () => {
  expect(validateEmail('test@example.com')).toBe(true);
  expect(validateEmail('invalid')).toBe(false);
  expect(validatePassword('short')).toBe(false);
  expect(validatePassword('ValidPass123!')).toBe(true);
});

// ✅ Good - Separate focused tests
describe('validateEmail', () => {
  test('returns true for valid email', () => {
    expect(validateEmail('test@example.com')).toBe(true);
  });

  test('returns false for email without @', () => {
    expect(validateEmail('invalid')).toBe(false);
  });
});

describe('validatePassword', () => {
  test('returns false for password shorter than 8 characters', () => {
    expect(validatePassword('short')).toBe(false);
  });

  test('returns true for valid password', () => {
    expect(validatePassword('ValidPass123!')).toBe(true);
  });
});
```

### Use Descriptive Test Names
```python
# ❌ Bad - Unclear test names
def test_user():
    ...

def test_validation():
    ...

# ✅ Good - Descriptive names
def test_create_user_with_valid_data_returns_user_id():
    ...

def test_create_user_with_missing_email_raises_validation_error():
    ...

def test_validate_email_returns_false_for_email_without_at_sign():
    ...
```

### Test Edge Cases
```javascript
describe('divide', () => {
  test('divides positive numbers', () => {
    expect(divide(10, 2)).toBe(5);
  });

  test('divides negative numbers', () => {
    expect(divide(-10, 2)).toBe(-5);
  });

  test('handles division by zero', () => {
    expect(() => divide(10, 0)).toThrow('Division by zero');
  });

  test('handles very large numbers', () => {
    expect(divide(Number.MAX_VALUE, 2)).toBeLessThan(Number.MAX_VALUE);
  });

  test('handles decimal results', () => {
    expect(divide(10, 3)).toBeCloseTo(3.333, 3);
  });
});
```

### Use Test Fixtures and Factories
```typescript
// ✅ Create reusable test data
class UserFactory {
  static create(overrides = {}) {
    return {
      id: '123',
      name: 'Test User',
      email: 'test@example.com',
      role: 'user',
      createdAt: new Date('2024-01-01'),
      ...overrides
    };
  }

  static createAdmin(overrides = {}) {
    return this.create({ role: 'admin', ...overrides });
  }
}

// Use in tests
test('admin can delete users', () => {
  const admin = UserFactory.createAdmin();
  const user = UserFactory.create();

  expect(canDelete(admin, user)).toBe(true);
});
```

### Mock External Dependencies
```python
# ✅ Mock external services
from unittest.mock import Mock, patch

def test_send_welcome_email():
    # Arrange
    email_service = Mock()
    user_service = UserService(email_service)

    # Act
    user_service.register_user('alice@example.com')

    # Assert
    email_service.send.assert_called_once_with(
        to='alice@example.com',
        template='welcome'
    )

@patch('requests.get')
def test_fetch_user_data(mock_get):
    # Arrange
    mock_get.return_value.json.return_value = {'id': 1, 'name': 'Alice'}

    # Act
    user = fetch_user_from_api(1)

    # Assert
    assert user['name'] == 'Alice'
    mock_get.assert_called_once_with('https://api.example.com/users/1')
```

## Integration Testing

### Test Component Interactions
```javascript
// ✅ Integration test with real database
describe('UserRepository integration', () => {
  let db;

  beforeAll(async () => {
    db = await setupTestDatabase();
  });

  afterAll(async () => {
    await db.close();
  });

  beforeEach(async () => {
    await db.clear(); // Clear data between tests
  });

  test('saves and retrieves user', async () => {
    const repo = new UserRepository(db);

    // Save user
    const userId = await repo.save({
      name: 'Alice',
      email: 'alice@example.com'
    });

    // Retrieve user
    const user = await repo.findById(userId);

    expect(user.name).toBe('Alice');
    expect(user.email).toBe('alice@example.com');
  });
});
```

### Use Test Containers for Dependencies
```python
# ✅ Use test containers for real dependencies
import pytest
from testcontainers.postgres import PostgresContainer

@pytest.fixture(scope='session')
def database():
    with PostgresContainer('postgres:15') as postgres:
        db_url = postgres.get_connection_url()
        # Run migrations
        run_migrations(db_url)
        yield db_url

def test_user_repository(database):
    repo = UserRepository(database)

    user_id = repo.create_user('Alice', 'alice@example.com')
    user = repo.get_user(user_id)

    assert user.name == 'Alice'
```

## End-to-End (E2E) Testing

### Test Complete User Flows
```javascript
// ✅ E2E test with Playwright
test('user can complete checkout flow', async ({ page }) => {
  // Navigate to products
  await page.goto('/products');

  // Add item to cart
  await page.click('[data-testid="add-to-cart-1"]');

  // View cart
  await page.click('[data-testid="cart-icon"]');
  await expect(page.locator('[data-testid="cart-item"]')).toHaveCount(1);

  // Proceed to checkout
  await page.click('[data-testid="checkout-button"]');

  // Fill shipping info
  await page.fill('[name="address"]', '123 Main St');
  await page.fill('[name="city"]', 'San Francisco');

  // Complete purchase
  await page.click('[data-testid="complete-order"]');

  // Verify success
  await expect(page.locator('[data-testid="order-success"]')).toBeVisible();
});
```

### Use Page Object Pattern
```typescript
// ✅ Page Object for maintainability
class LoginPage {
  constructor(private page: Page) {}

  async goto() {
    await this.page.goto('/login');
  }

  async login(email: string, password: string) {
    await this.page.fill('[name="email"]', email);
    await this.page.fill('[name="password"]', password);
    await this.page.click('[data-testid="login-button"]');
  }

  async getErrorMessage() {
    return this.page.textContent('[data-testid="error-message"]');
  }
}

// Use in tests
test('shows error for invalid credentials', async ({ page }) => {
  const loginPage = new LoginPage(page);

  await loginPage.goto();
  await loginPage.login('wrong@example.com', 'wrongpass');

  const error = await loginPage.getErrorMessage();
  expect(error).toBe('Invalid credentials');
});
```

## Test Coverage

### Aim for Meaningful Coverage
```bash
# Run with coverage
npm test -- --coverage
pytest --cov=src --cov-report=html

# Coverage guidelines:
# - Unit tests: 80%+ coverage
# - Critical paths: 100% coverage
# - Total project: 70%+ coverage
```

### Don't Chase 100% Coverage
Focus on:
- ✅ Business logic
- ✅ Edge cases
- ✅ Error handling
- ✅ Critical user paths
- ❌ Trivial getters/setters
- ❌ Framework code
- ❌ Generated code

## Testing Anti-Patterns to Avoid

### ❌ Test Implementation Details
```javascript
// Bad
test('uses cache', () => {
  const service = new UserService();
  service.getUser(123);
  expect(service.cache.has(123)).toBe(true); // Implementation detail!
});

// Good
test('returns same user on repeated calls', async () => {
  const service = new UserService();
  const user1 = await service.getUser(123);
  const user2 = await service.getUser(123);
  expect(user1).toEqual(user2);
});
```

### ❌ Brittle Tests
```javascript
// Bad - Breaks when order changes
test('displays users', () => {
  render(<UserList users={users} />);
  expect(screen.getByText('Alice')).toBeInTheDocument();
  expect(screen.getByText('Bob')).toBeInTheDocument();
});

// Good - Tests presence, not order
test('displays all users', () => {
  render(<UserList users={users} />);
  expect(screen.getAllByRole('listitem')).toHaveLength(2);
  expect(screen.getByText('Alice')).toBeInTheDocument();
  expect(screen.getByText('Bob')).toBeInTheDocument();
});
```

### ❌ Slow Tests
```python
# Bad - Actually calls API
def test_fetch_user():
    user = fetch_user_from_api(123)  # Slow network call!
    assert user.name == 'Alice'

# Good - Mock network call
def test_fetch_user(mock_requests):
    mock_requests.get.return_value.json.return_value = {'name': 'Alice'}
    user = fetch_user_from_api(123)
    assert user.name == 'Alice'
```

## Testing Checklist

- [ ] Tests follow AAA pattern
- [ ] Test names clearly describe what is tested
- [ ] Each test is independent
- [ ] Tests are fast (unit tests < 100ms)
- [ ] Edge cases are covered
- [ ] Error conditions are tested
- [ ] External dependencies are mocked (unit tests)
- [ ] Tests use factories/fixtures for test data
- [ ] Integration tests use real dependencies
- [ ] E2E tests cover critical user flows
- [ ] Code coverage is meaningful (not just high)
- [ ] Tests don't test implementation details
- [ ] Tests are deterministic (no flaky tests)
- [ ] Tests are maintainable and readable

## Resources

- [Testing Best Practices](https://testingjavascript.com/)
- [Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html)
- [TDD by Example](https://www.amazon.com/Test-Driven-Development-Kent-Beck/dp/0321146530)
