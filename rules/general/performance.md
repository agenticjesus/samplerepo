---
title: Performance Best Practices
category: general
description: Guidelines for writing performant code
tags: [performance, optimization, scalability, efficiency]
---

# Performance Best Practices

## Purpose
Provide guidelines for writing efficient code that performs well at scale.

## Core Principles

### 1. Premature Optimization is the Root of All Evil
- Write clear, correct code first
- Measure performance before optimizing
- Optimize only when necessary
- Profile to find actual bottlenecks

### 2. Algorithmic Efficiency Matters Most
A better algorithm beats micro-optimizations:
- O(n²) → O(n log n): Huge improvement
- Better data structure: Often the biggest win
- Caching: Avoid repeated work

### 3. Measure, Don't Guess
Always profile before optimizing:
```bash
# JavaScript/Node.js
node --prof app.js
node --prof-process isolate-*.log

# Python
python -m cProfile -o output.prof script.py
python -m pstats output.prof

# Browser
# Use Chrome DevTools Performance tab
```

## Algorithm Complexity

### Choose the Right Data Structure

```javascript
// ❌ Slow - O(n) lookup
const users = [];
function findUser(id) {
  return users.find(u => u.id === id);  // O(n)
}

// ✅ Fast - O(1) lookup
const users = new Map();
function findUser(id) {
  return users.get(id);  // O(1)
}
```

### Avoid N+1 Queries

```python
# ❌ N+1 query problem - Makes N database calls
users = User.query.all()
for user in users:
    # Each iteration makes a separate query!
    posts = Post.query.filter_by(user_id=user.id).all()
    print(f"{user.name} has {len(posts)} posts")

# ✅ Single query with join - Makes 1 database call
users = User.query.options(
    joinedload(User.posts)
).all()
for user in users:
    print(f"{user.name} has {len(user.posts)} posts")
```

### Use Appropriate Algorithms

```typescript
// ❌ Bubble sort - O(n²)
function bubbleSort(arr: number[]): number[] {
  for (let i = 0; i < arr.length; i++) {
    for (let j = 0; j < arr.length - i - 1; j++) {
      if (arr[j] > arr[j + 1]) {
        [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];
      }
    }
  }
  return arr;
}

// ✅ Built-in sort - O(n log n)
function sort(arr: number[]): number[] {
  return [...arr].sort((a, b) => a - b);
}
```

## Caching Strategies

### Memoization
```javascript
// ✅ Cache expensive calculations
function memoize(fn) {
  const cache = new Map();
  return (...args) => {
    const key = JSON.stringify(args);
    if (cache.has(key)) {
      return cache.get(key);
    }
    const result = fn(...args);
    cache.set(key, result);
    return result;
  };
}

// Expensive Fibonacci
const fibonacci = memoize((n) => {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);
});
```

### HTTP Caching
```typescript
// ✅ Set proper cache headers
app.get('/api/products', (req, res) => {
  res.set({
    'Cache-Control': 'public, max-age=300',  // 5 minutes
    'ETag': generateETag(products)
  });
  res.json(products);
});

// ✅ Cache static assets
app.use(express.static('public', {
  maxAge: '1y',  // Cache for 1 year
  immutable: true
}));
```

### Application-Level Caching
```python
# ✅ Use Redis for caching
import redis
import json

cache = redis.Redis(host='localhost', port=6379)

def get_user(user_id: int) -> dict:
    # Try cache first
    cached = cache.get(f'user:{user_id}')
    if cached:
        return json.loads(cached)

    # Cache miss - fetch from database
    user = database.get_user(user_id)

    # Store in cache (expire after 1 hour)
    cache.setex(
        f'user:{user_id}',
        3600,
        json.dumps(user)
    )

    return user
```

## Database Performance

### Use Indexes
```sql
-- ✅ Create indexes for frequently queried columns
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_created_at ON orders(created_at);

-- ✅ Composite indexes for multi-column queries
CREATE INDEX idx_orders_user_status ON orders(user_id, status);
```

### Limit and Paginate
```typescript
// ❌ Fetch all records
const users = await db.query('SELECT * FROM users');

// ✅ Paginate results
const pageSize = 20;
const offset = (page - 1) * pageSize;

const users = await db.query(
  'SELECT * FROM users LIMIT $1 OFFSET $2',
  [pageSize, offset]
);
```

### Select Only Needed Columns
```python
# ❌ Select all columns
users = db.execute('SELECT * FROM users').fetchall()

# ✅ Select only needed columns
users = db.execute(
    'SELECT id, name, email FROM users'
).fetchall()
```

### Batch Operations
```javascript
// ❌ Multiple individual inserts
for (const user of users) {
  await db.query('INSERT INTO users VALUES ($1, $2)', [user.name, user.email]);
}

// ✅ Single batch insert
const values = users.map(u => `('${u.name}', '${u.email}')`).join(',');
await db.query(`INSERT INTO users (name, email) VALUES ${values}`);

// ✅ Even better - use parameterized batch insert
await db.query(
  'INSERT INTO users (name, email) VALUES ($1)',
  [users.map(u => [u.name, u.email])]
);
```

## Frontend Performance

### Code Splitting
```javascript
// ✅ Lazy load routes (React)
import { lazy, Suspense } from 'react';

const Dashboard = lazy(() => import('./Dashboard'));
const Profile = lazy(() => import('./Profile'));

function App() {
  return (
    <Suspense fallback={<Loading />}>
      <Routes>
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/profile" element={<Profile />} />
      </Routes>
    </Suspense>
  );
}
```

### Optimize Images
```html
<!-- ✅ Use appropriate image formats -->
<picture>
  <source srcset="image.webp" type="image/webp">
  <source srcset="image.jpg" type="image/jpeg">
  <img src="image.jpg" alt="Description">
</picture>

<!-- ✅ Lazy load images -->
<img src="image.jpg" loading="lazy" alt="Description">

<!-- ✅ Use responsive images -->
<img
  srcset="small.jpg 300w, medium.jpg 600w, large.jpg 1200w"
  sizes="(max-width: 600px) 300px, (max-width: 1200px) 600px, 1200px"
  src="medium.jpg"
  alt="Description"
>
```

### Minimize Bundle Size
```javascript
// ❌ Import entire library
import _ from 'lodash';

// ✅ Import only what you need
import debounce from 'lodash/debounce';

// ✅ Use tree-shakeable imports
import { debounce } from 'lodash-es';
```

### Virtual Scrolling
```typescript
// ✅ Use virtual scrolling for long lists
import { FixedSizeList } from 'react-window';

function LargeList({ items }) {
  return (
    <FixedSizeList
      height={600}
      itemCount={items.length}
      itemSize={50}
      width="100%"
    >
      {({ index, style }) => (
        <div style={style}>
          {items[index].name}
        </div>
      )}
    </FixedSizeList>
  );
}
```

### Debounce and Throttle
```javascript
// ✅ Debounce search input
import { debounce } from 'lodash';

const handleSearch = debounce((query) => {
  fetchSearchResults(query);
}, 300);

// ✅ Throttle scroll handler
import { throttle } from 'lodash';

const handleScroll = throttle(() => {
  updateScrollPosition();
}, 100);
```

## Memory Management

### Avoid Memory Leaks

#### Clear Event Listeners
```javascript
// ❌ Memory leak - listeners not removed
class Component {
  constructor() {
    window.addEventListener('resize', this.handleResize);
  }
}

// ✅ Clean up listeners
class Component {
  constructor() {
    this.handleResize = this.handleResize.bind(this);
    window.addEventListener('resize', this.handleResize);
  }

  destroy() {
    window.removeEventListener('resize', this.handleResize);
  }
}
```

#### Clear Timers
```javascript
// ❌ Timer continues running
setInterval(() => {
  updateData();
}, 1000);

// ✅ Clear timer when done
const timerId = setInterval(() => {
  updateData();
}, 1000);

// Later, when component unmounts:
clearInterval(timerId);
```

#### Weak References
```javascript
// ✅ Use WeakMap for caching when appropriate
const cache = new WeakMap();  // Allows garbage collection

function getCachedData(obj) {
  if (cache.has(obj)) {
    return cache.get(obj);
  }

  const data = expensiveComputation(obj);
  cache.set(obj, data);
  return data;
}
```

## Network Performance

### Parallel Requests
```javascript
// ❌ Sequential requests - slow
const user = await fetchUser(userId);
const posts = await fetchPosts(userId);
const comments = await fetchComments(userId);

// ✅ Parallel requests - fast
const [user, posts, comments] = await Promise.all([
  fetchUser(userId),
  fetchPosts(userId),
  fetchComments(userId)
]);
```

### Request Batching
```typescript
// ✅ Batch multiple requests into one
class RequestBatcher {
  private pending: Array<{ id: string; resolve: Function }> = [];
  private timeout: NodeJS.Timeout | null = null;

  get(id: string): Promise<any> {
    return new Promise((resolve) => {
      this.pending.push({ id, resolve });

      if (!this.timeout) {
        this.timeout = setTimeout(() => this.flush(), 10);
      }
    });
  }

  private async flush() {
    const batch = this.pending.splice(0);
    this.timeout = null;

    const ids = batch.map(item => item.id);
    const results = await fetchBatch(ids);

    batch.forEach(({ id, resolve }) => {
      resolve(results[id]);
    });
  }
}
```

### Compression
```javascript
// ✅ Enable compression
const compression = require('compression');

app.use(compression({
  level: 6,  // Compression level (0-9)
  threshold: 1024  // Only compress responses > 1KB
}));
```

## Computational Performance

### Avoid Blocking Operations
```python
# ❌ Blocking I/O
def process_files():
    for file in files:
        data = read_file(file)  # Blocks
        process_data(data)

# ✅ Async I/O
import asyncio

async def process_files():
    tasks = [process_file(file) for file in files]
    await asyncio.gather(*tasks)

async def process_file(file):
    data = await read_file_async(file)
    await process_data(data)
```

### Use Worker Threads
```javascript
// ✅ Offload CPU-intensive work to worker threads
const { Worker } = require('worker_threads');

function runHeavyComputation(data) {
  return new Promise((resolve, reject) => {
    const worker = new Worker('./worker.js', {
      workerData: data
    });

    worker.on('message', resolve);
    worker.on('error', reject);
  });
}

// worker.js
const { parentPort, workerData } = require('worker_threads');

const result = heavyComputation(workerData);
parentPort.postMessage(result);
```

## Monitoring and Profiling

### Performance Metrics
```javascript
// ✅ Track performance metrics
console.time('database-query');
const users = await db.query('SELECT * FROM users');
console.timeEnd('database-query');

// ✅ Use Performance API
const start = performance.now();
await expensiveOperation();
const end = performance.now();
console.log(`Operation took ${end - start}ms`);
```

### Application Performance Monitoring
```typescript
// ✅ Use APM tools (e.g., New Relic, DataDog)
import * as apm from 'elastic-apm-node';

apm.start({
  serviceName: 'my-app',
  serverUrl: 'https://apm-server:8200'
});

// Transactions are automatically tracked
// Custom spans for specific operations
const span = apm.startSpan('expensive-calculation');
const result = expensiveCalculation();
span?.end();
```

## Performance Checklist

- [ ] Measure before optimizing (profile, benchmark)
- [ ] Use appropriate data structures
- [ ] Avoid N+1 queries
- [ ] Implement caching where beneficial
- [ ] Use database indexes for frequently queried columns
- [ ] Paginate large result sets
- [ ] Code split and lazy load frontend assets
- [ ] Optimize and lazy load images
- [ ] Minimize bundle size
- [ ] Debounce/throttle frequent operations
- [ ] Clean up event listeners and timers
- [ ] Use parallel requests where possible
- [ ] Enable compression for HTTP responses
- [ ] Offload heavy computation to workers
- [ ] Monitor performance in production

## Resources

- [Web.dev Performance](https://web.dev/performance/)
- [Google PageSpeed Insights](https://pagespeed.web.dev/)
- [Chrome DevTools](https://developer.chrome.com/docs/devtools/)
- [Lighthouse](https://developers.google.com/web/tools/lighthouse)
