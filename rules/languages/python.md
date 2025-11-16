---
title: Python Best Practices
category: languages
description: Python-specific coding standards and best practices
tags: [python, pep8, type-hints, backend]
---

# Python Best Practices

## Purpose
Provide Python-specific guidelines for writing clean, Pythonic, and maintainable code.

## PEP 8 Style Guide

Follow [PEP 8](https://peps.python.org/pep-0008/) for code style:

### Naming Conventions

```python
# ✅ Functions and variables: snake_case
def calculate_total_price(items):
    total_price = sum(item.price for item in items)
    return total_price

# ✅ Classes: PascalCase
class UserAccount:
    pass

# ✅ Constants: SCREAMING_SNAKE_CASE
MAX_RETRIES = 3
API_TIMEOUT_SECONDS = 30

# ✅ Private members: prefix with single underscore
class BankAccount:
    def __init__(self):
        self._balance = 0  # "private" attribute

    def _calculate_interest(self):  # "private" method
        return self._balance * 0.05
```

### Imports
```python
# ✅ Order imports correctly
# 1. Standard library
import os
import sys
from datetime import datetime

# 2. Third-party packages
import requests
from flask import Flask

# 3. Local imports
from myapp.models import User
from myapp.utils import format_date

# ❌ Avoid wildcard imports
from module import *  # Don't do this

# ✅ Be explicit
from module import function1, function2
```

## Type Hints

### Use Type Hints for All Functions
```python
# ❌ No type hints
def calculate_total(items, tax_rate):
    return sum(item.price for item in items) * (1 + tax_rate)

# ✅ With type hints
from typing import List

def calculate_total(items: List[Item], tax_rate: float) -> float:
    """Calculate total price including tax."""
    return sum(item.price for item in items) * (1 + tax_rate)
```

### Common Type Hints
```python
from typing import (
    List, Dict, Set, Tuple, Optional, Union,
    Any, Callable, TypeVar, Generic
)

# Basic types
def greet(name: str) -> str:
    return f"Hello, {name}"

# Collections
def process_items(items: List[str]) -> Dict[str, int]:
    return {item: len(item) for item in items}

# Optional (can be None)
def find_user(user_id: int) -> Optional[User]:
    return database.get(user_id)  # May return None

# Union types
def format_id(id: Union[int, str]) -> str:
    return str(id)

# Callable
def apply_operation(func: Callable[[int, int], int], a: int, b: int) -> int:
    return func(a, b)

# Generic types
T = TypeVar('T')

def first_item(items: List[T]) -> Optional[T]:
    return items[0] if items else None
```

### Type Aliases
```python
# ✅ Create type aliases for complex types
from typing import Dict, List, Tuple

UserId = int
UserData = Dict[str, Union[str, int]]
Coordinate = Tuple[float, float]

def get_user_location(user_id: UserId) -> Coordinate:
    return (37.7749, -122.4194)
```

## Pythonic Code

### List Comprehensions
```python
# ❌ Verbose loop
squares = []
for i in range(10):
    squares.append(i ** 2)

# ✅ List comprehension
squares = [i ** 2 for i in range(10)]

# ✅ With condition
even_squares = [i ** 2 for i in range(10) if i % 2 == 0]

# ✅ Dict comprehension
word_lengths = {word: len(word) for word in words}

# ✅ Set comprehension
unique_lengths = {len(word) for word in words}
```

### Generator Expressions
```python
# ✅ Use generators for large sequences
# Instead of creating list in memory
sum_of_squares = sum([i ** 2 for i in range(1000000)])

# Use generator (memory efficient)
sum_of_squares = sum(i ** 2 for i in range(1000000))
```

### Context Managers
```python
# ❌ Manual file handling
f = open('file.txt', 'r')
try:
    data = f.read()
finally:
    f.close()

# ✅ Use context manager
with open('file.txt', 'r') as f:
    data = f.read()

# ✅ Custom context manager
from contextlib import contextmanager

@contextmanager
def database_transaction(db):
    try:
        yield db
        db.commit()
    except Exception:
        db.rollback()
        raise

# Usage
with database_transaction(db) as conn:
    conn.execute('INSERT INTO users VALUES (...)')
```

### Enumerate and Zip
```python
# ❌ Manual indexing
for i in range(len(items)):
    print(i, items[i])

# ✅ Use enumerate
for i, item in enumerate(items):
    print(i, item)

# ✅ Use zip for parallel iteration
names = ['Alice', 'Bob', 'Charlie']
ages = [30, 25, 35]

for name, age in zip(names, ages):
    print(f"{name} is {age} years old")
```

### Unpacking
```python
# ✅ Unpacking sequences
first, *middle, last = [1, 2, 3, 4, 5]
# first = 1, middle = [2, 3, 4], last = 5

# ✅ Unpacking in function calls
def greet(first_name, last_name):
    return f"Hello, {first_name} {last_name}"

name_parts = ['Alice', 'Johnson']
greeting = greet(*name_parts)

# ✅ Unpacking dictionaries
user_data = {'name': 'Alice', 'age': 30}
user = User(**user_data)
```

### Default Dict and Counter
```python
from collections import defaultdict, Counter

# ✅ Use defaultdict instead of checking keys
word_count = defaultdict(int)
for word in words:
    word_count[word] += 1

# ✅ Even better: use Counter
word_count = Counter(words)
most_common = word_count.most_common(5)
```

## Classes and OOP

### Data Classes
```python
# ❌ Manual class definition
class User:
    def __init__(self, name: str, email: str, age: int):
        self.name = name
        self.email = email
        self.age = age

    def __repr__(self):
        return f"User(name={self.name}, email={self.email}, age={self.age})"

# ✅ Use dataclass
from dataclasses import dataclass

@dataclass
class User:
    name: str
    email: str
    age: int

# ✅ With default values
@dataclass
class User:
    name: str
    email: str
    age: int = 0
    active: bool = True
```

### Properties
```python
# ✅ Use properties for computed attributes
class Circle:
    def __init__(self, radius: float):
        self._radius = radius

    @property
    def radius(self) -> float:
        return self._radius

    @radius.setter
    def radius(self, value: float) -> None:
        if value < 0:
            raise ValueError("Radius cannot be negative")
        self._radius = value

    @property
    def area(self) -> float:
        return 3.14159 * self._radius ** 2

# Usage
circle = Circle(5)
print(circle.area)  # Computed property
circle.radius = 10  # Uses setter
```

### Abstract Base Classes
```python
from abc import ABC, abstractmethod

# ✅ Define interfaces with ABC
class PaymentProcessor(ABC):
    @abstractmethod
    def process_payment(self, amount: float) -> bool:
        """Process a payment. Must be implemented by subclasses."""
        pass

    @abstractmethod
    def refund_payment(self, transaction_id: str) -> bool:
        """Refund a payment. Must be implemented by subclasses."""
        pass

class StripeProcessor(PaymentProcessor):
    def process_payment(self, amount: float) -> bool:
        # Implementation
        return True

    def refund_payment(self, transaction_id: str) -> bool:
        # Implementation
        return True
```

## Error Handling

### Specific Exceptions
```python
# ❌ Bare except
try:
    result = risky_operation()
except:  # Too broad!
    handle_error()

# ✅ Specific exceptions
try:
    result = risky_operation()
except ValueError as e:
    handle_value_error(e)
except FileNotFoundError as e:
    handle_missing_file(e)
except Exception as e:
    # Catch-all for unexpected errors
    log_error(e)
    raise
```

### Custom Exceptions
```python
# ✅ Create custom exceptions
class ValidationError(Exception):
    """Raised when validation fails."""
    pass

class UserNotFoundError(Exception):
    """Raised when user cannot be found."""
    def __init__(self, user_id: int):
        self.user_id = user_id
        super().__init__(f"User {user_id} not found")

# Usage
def get_user(user_id: int) -> User:
    user = database.get(user_id)
    if user is None:
        raise UserNotFoundError(user_id)
    return user
```

### Context Manager for Resources
```python
# ✅ Use finally for cleanup
try:
    connection = database.connect()
    # Use connection
finally:
    connection.close()

# ✅ Better: use context manager
with database.connect() as connection:
    # Use connection
    pass  # Automatically closed
```

## Functional Programming

### Map, Filter, Reduce
```python
from functools import reduce

numbers = [1, 2, 3, 4, 5]

# ✅ Map
squared = list(map(lambda x: x ** 2, numbers))
# or better: [x ** 2 for x in numbers]

# ✅ Filter
evens = list(filter(lambda x: x % 2 == 0, numbers))
# or better: [x for x in numbers if x % 2 == 0]

# ✅ Reduce
total = reduce(lambda acc, x: acc + x, numbers, 0)
# or better: sum(numbers)
```

### Lambda Functions
```python
# ✅ Use lambda for simple functions
sorted_users = sorted(users, key=lambda u: u.age)

# ❌ Don't use lambda for complex logic
process = lambda x: x if x > 0 else -x if x < -10 else 0  # Too complex!

# ✅ Use a regular function instead
def process(x: int) -> int:
    if x > 0:
        return x
    elif x < -10:
        return -x
    else:
        return 0
```

### Decorators
```python
# ✅ Common decorators
from functools import wraps
import time

def timer(func):
    """Decorator to time function execution."""
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"{func.__name__} took {end - start:.2f}s")
        return result
    return wrapper

def retry(max_attempts: int = 3):
    """Decorator to retry function on failure."""
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(max_attempts):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts - 1:
                        raise
                    print(f"Attempt {attempt + 1} failed: {e}")
            return None
        return wrapper
    return decorator

# Usage
@timer
@retry(max_attempts=3)
def fetch_data(url: str) -> dict:
    response = requests.get(url)
    return response.json()
```

## Async/Await

### Async Functions
```python
import asyncio
import aiohttp

# ✅ Async function
async def fetch_url(url: str) -> str:
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as response:
            return await response.text()

# ✅ Parallel async operations
async def fetch_all(urls: List[str]) -> List[str]:
    tasks = [fetch_url(url) for url in urls]
    return await asyncio.gather(*tasks)

# Running async code
if __name__ == '__main__':
    urls = ['http://example.com', 'http://example.org']
    results = asyncio.run(fetch_all(urls))
```

## Testing

### Pytest Best Practices
```python
import pytest

# ✅ Use fixtures
@pytest.fixture
def sample_user():
    return User(name='Alice', email='alice@example.com', age=30)

def test_user_creation(sample_user):
    assert sample_user.name == 'Alice'
    assert sample_user.email == 'alice@example.com'

# ✅ Parametrize tests
@pytest.mark.parametrize('email,expected', [
    ('test@example.com', True),
    ('invalid-email', False),
    ('test@', False),
])
def test_email_validation(email, expected):
    assert validate_email(email) == expected

# ✅ Test exceptions
def test_division_by_zero():
    with pytest.raises(ZeroDivisionError):
        divide(10, 0)
```

## Performance

### Use Built-in Functions
```python
# ✅ Built-in functions are optimized
numbers = range(1000000)

# Faster
total = sum(numbers)

# Slower
total = 0
for n in numbers:
    total += n
```

### String Building
```python
# ❌ Slow - creates new string each time
result = ''
for word in words:
    result += word + ' '

# ✅ Fast - join is optimized
result = ' '.join(words)
```

## Best Practices Checklist

- [ ] Follow PEP 8 style guide
- [ ] Use type hints for all functions
- [ ] Use list/dict comprehensions appropriately
- [ ] Use context managers for resources
- [ ] Prefer specific exceptions over bare except
- [ ] Use dataclasses for simple data structures
- [ ] Use properties for computed attributes
- [ ] Follow naming conventions (snake_case, PascalCase)
- [ ] Use enumerate and zip for iterations
- [ ] Leverage standard library (collections, itertools, functools)
- [ ] Write docstrings for public APIs
- [ ] Use f-strings for string formatting
- [ ] Avoid mutable default arguments
- [ ] Use generators for large sequences

## Resources

- [PEP 8](https://peps.python.org/pep-0008/)
- [Python Type Hints](https://docs.python.org/3/library/typing.html)
- [The Hitchhiker's Guide to Python](https://docs.python-guide.org/)
- [Effective Python](https://effectivepython.com/)
