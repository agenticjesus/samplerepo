---
title: Security Best Practices
category: security
description: Essential security guidelines for AI-generated code
tags: [security, vulnerabilities, OWASP, authentication, authorization]
---

# Security Best Practices

## Purpose
Ensure all code generated follows security best practices and prevents common vulnerabilities.

## Core Security Principles

### 1. Defense in Depth
Implement multiple layers of security controls. Never rely on a single security mechanism.

### 2. Principle of Least Privilege
Grant only the minimum permissions necessary for functionality.

### 3. Fail Securely
When errors occur, fail in a secure state. Never expose sensitive information in error messages.

### 4. Never Trust User Input
All input is potentially malicious until proven otherwise. Always validate and sanitize.

### 5. Keep Security Simple
Complex security mechanisms are more prone to errors. Keep it simple and maintainable.

## OWASP Top 10 Prevention

### 1. Injection Prevention

#### SQL Injection
Always use parameterized queries:

```python
# ❌ NEVER - Vulnerable to SQL injection
def get_user(username):
    query = f"SELECT * FROM users WHERE username = '{username}'"
    return db.execute(query)

# ✅ ALWAYS - Use parameterized queries
def get_user(username):
    query = "SELECT * FROM users WHERE username = ?"
    return db.execute(query, (username,))

# ✅ Or use ORM
def get_user(username):
    return User.query.filter_by(username=username).first()
```

#### Command Injection
Never pass user input directly to system commands:

```javascript
// ❌ NEVER - Command injection vulnerability
const exec = require('child_process').exec;
exec(`ping ${userInput}`);

// ✅ ALWAYS - Validate and use safe APIs
const { execFile } = require('child_process');
const ip = validateIP(userInput);
if (!ip) throw new Error('Invalid IP');
execFile('ping', ['-c', '4', ip]);
```

#### NoSQL Injection
Validate input types and use proper query builders:

```javascript
// ❌ NEVER - NoSQL injection
db.collection('users').find({ username: req.body.username });

// ✅ ALWAYS - Validate and sanitize
const username = String(req.body.username);
if (!/^[a-zA-Z0-9_]+$/.test(username)) {
  throw new Error('Invalid username');
}
db.collection('users').find({ username });
```

### 2. Authentication & Session Management

#### Password Storage
Always hash passwords with strong algorithms:

```python
# ❌ NEVER - Plain text or weak hashing
password = user_input
# or
password = hashlib.md5(user_input.encode()).hexdigest()

# ✅ ALWAYS - Use bcrypt, scrypt, or Argon2
import bcrypt

def hash_password(password: str) -> str:
    salt = bcrypt.gensalt(rounds=12)
    return bcrypt.hashpw(password.encode(), salt).decode()

def verify_password(password: str, hashed: str) -> bool:
    return bcrypt.checkpw(password.encode(), hashed.encode())
```

#### Session Management
```typescript
// ✅ Secure session configuration
app.use(session({
  secret: process.env.SESSION_SECRET, // From environment
  name: 'sessionId', // Don't use default 'connect.sid'
  resave: false,
  saveUninitialized: false,
  cookie: {
    secure: true,        // HTTPS only
    httpOnly: true,      // No JavaScript access
    maxAge: 3600000,     // 1 hour
    sameSite: 'strict'   // CSRF protection
  }
}));
```

#### JWT Best Practices
```javascript
// ✅ Secure JWT implementation
const jwt = require('jsonwebtoken');

function generateToken(userId) {
  return jwt.sign(
    { userId },
    process.env.JWT_SECRET,
    {
      expiresIn: '1h',
      issuer: 'your-app',
      audience: 'your-app-users'
    }
  );
}

function verifyToken(token) {
  try {
    return jwt.verify(token, process.env.JWT_SECRET, {
      issuer: 'your-app',
      audience: 'your-app-users'
    });
  } catch (error) {
    // Invalid token
    return null;
  }
}
```

### 3. Sensitive Data Exposure

#### Never Hardcode Secrets
```javascript
// ❌ NEVER - Hardcoded secrets
const API_KEY = 'sk_live_abc123xyz789';
const DB_PASSWORD = 'myPassword123';

// ✅ ALWAYS - Use environment variables
const API_KEY = process.env.API_KEY;
const DB_PASSWORD = process.env.DB_PASSWORD;

// Validate they exist
if (!API_KEY || !DB_PASSWORD) {
  throw new Error('Required environment variables missing');
}
```

#### Encrypt Sensitive Data
```python
# ✅ Encrypt sensitive data at rest
from cryptography.fernet import Fernet

class SecureStorage:
    def __init__(self):
        # Key should be stored securely (e.g., AWS KMS, HashiCorp Vault)
        self.key = os.environ['ENCRYPTION_KEY'].encode()
        self.cipher = Fernet(self.key)

    def encrypt(self, data: str) -> str:
        return self.cipher.encrypt(data.encode()).decode()

    def decrypt(self, encrypted_data: str) -> str:
        return self.cipher.decrypt(encrypted_data.encode()).decode()
```

#### Secure Data Transmission
```javascript
// ✅ Always use HTTPS
const https = require('https');
const fs = require('fs');

const options = {
  key: fs.readFileSync('private-key.pem'),
  cert: fs.readFileSync('certificate.pem'),
  minVersion: 'TLSv1.2', // Require TLS 1.2 or higher
};

https.createServer(options, app).listen(443);
```

### 4. XML External Entities (XXE)

```python
# ❌ NEVER - Vulnerable to XXE
import xml.etree.ElementTree as ET
tree = ET.parse(user_file)

# ✅ ALWAYS - Disable external entities
import defusedxml.ElementTree as ET
tree = ET.parse(user_file)
```

### 5. Broken Access Control

#### Implement Authorization Checks
```typescript
// ❌ NEVER - No authorization check
app.delete('/api/users/:id', async (req, res) => {
  await User.delete(req.params.id);
  res.json({ success: true });
});

// ✅ ALWAYS - Check authorization
app.delete('/api/users/:id', requireAuth, async (req, res) => {
  const userId = req.params.id;

  // Check if user can delete this account
  if (req.user.id !== userId && !req.user.isAdmin) {
    return res.status(403).json({ error: 'Forbidden' });
  }

  await User.delete(userId);
  res.json({ success: true });
});
```

#### Prevent Insecure Direct Object References (IDOR)
```python
# ❌ NEVER - IDOR vulnerability
@app.route('/api/documents/<doc_id>')
def get_document(doc_id):
    return Document.get(doc_id)

# ✅ ALWAYS - Verify ownership
@app.route('/api/documents/<doc_id>')
@require_auth
def get_document(doc_id):
    doc = Document.get(doc_id)
    if doc.owner_id != current_user.id:
        abort(403, 'Access denied')
    return doc
```

### 6. Security Misconfiguration

#### Secure Headers
```javascript
// ✅ Use helmet for secure headers
const helmet = require('helmet');

app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      scriptSrc: ["'self'"],
      imgSrc: ["'self'", 'data:', 'https:'],
    },
  },
  hsts: {
    maxAge: 31536000,
    includeSubDomains: true,
    preload: true
  },
}));
```

#### Disable Debug Mode in Production
```python
# ✅ Environment-based configuration
import os

DEBUG = os.environ.get('ENVIRONMENT') != 'production'
SECRET_KEY = os.environ.get('SECRET_KEY')

if not SECRET_KEY:
    raise ValueError('SECRET_KEY must be set')
```

### 7. Cross-Site Scripting (XSS)

#### Output Encoding
```javascript
// ❌ NEVER - Direct HTML insertion
element.innerHTML = userInput;

// ✅ ALWAYS - Use textContent or sanitize
element.textContent = userInput;

// Or use a sanitization library
import DOMPurify from 'dompurify';
element.innerHTML = DOMPurify.sanitize(userInput);
```

#### Content Security Policy
```html
<!-- ✅ Implement CSP headers -->
<meta http-equiv="Content-Security-Policy"
      content="default-src 'self'; script-src 'self' 'nonce-{random}'">
```

### 8. Insecure Deserialization

```python
# ❌ NEVER - Pickle with untrusted data
import pickle
data = pickle.loads(user_input)  # Can execute arbitrary code!

# ✅ ALWAYS - Use safe serialization
import json
data = json.loads(user_input)  # Safe for data, not objects
```

### 9. Using Components with Known Vulnerabilities

#### Regular Dependency Updates
```bash
# Check for vulnerabilities
npm audit
pip check

# Update dependencies
npm update
pip install --upgrade -r requirements.txt
```

#### Lock Dependencies
```json
// ✅ Use lockfiles (package-lock.json, yarn.lock)
{
  "dependencies": {
    "express": "4.18.2"  // Specific version
  }
}
```

### 10. Insufficient Logging & Monitoring

```typescript
// ✅ Comprehensive security logging
import winston from 'winston';

const logger = winston.createLogger({
  level: 'info',
  format: winston.format.json(),
  transports: [
    new winston.transports.File({ filename: 'security.log' })
  ]
});

// Log security events
app.post('/login', async (req, res) => {
  try {
    const user = await authenticate(req.body);

    logger.info('Login success', {
      userId: user.id,
      ip: req.ip,
      userAgent: req.get('user-agent')
    });

    res.json({ token: generateToken(user) });
  } catch (error) {
    logger.warn('Login failed', {
      username: req.body.username,
      ip: req.ip,
      reason: error.message
    });

    // Don't reveal why login failed
    res.status(401).json({ error: 'Invalid credentials' });
  }
});
```

## Additional Security Guidelines

### Input Validation

```typescript
// ✅ Whitelist validation
function validateEmail(email: string): boolean {
  const emailRegex = /^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/;
  return emailRegex.test(email);
}

function validateUsername(username: string): boolean {
  // Only allow alphanumeric and underscore
  return /^[a-zA-Z0-9_]{3,20}$/.test(username);
}

// Validate before use
if (!validateEmail(req.body.email)) {
  return res.status(400).json({ error: 'Invalid email format' });
}
```

### Rate Limiting

```javascript
// ✅ Implement rate limiting
const rateLimit = require('express-rate-limit');

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 5, // 5 requests per window
  message: 'Too many login attempts, please try again later'
});

app.post('/login', loginLimiter, loginHandler);
```

### CSRF Protection

```javascript
// ✅ Use CSRF tokens
const csrf = require('csurf');
const csrfProtection = csrf({ cookie: true });

app.get('/form', csrfProtection, (req, res) => {
  res.render('form', { csrfToken: req.csrfToken() });
});

app.post('/submit', csrfProtection, (req, res) => {
  // Process form
});
```

### Secure File Uploads

```python
# ✅ Secure file upload handling
import os
from werkzeug.utils import secure_filename

ALLOWED_EXTENSIONS = {'png', 'jpg', 'jpeg', 'gif'}
MAX_FILE_SIZE = 5 * 1024 * 1024  # 5MB

def allowed_file(filename):
    return '.' in filename and \
           filename.rsplit('.', 1)[1].lower() in ALLOWED_EXTENSIONS

@app.route('/upload', methods=['POST'])
def upload_file():
    if 'file' not in request.files:
        return 'No file', 400

    file = request.files['file']

    # Validate file
    if not file or not allowed_file(file.filename):
        return 'Invalid file type', 400

    if len(file.read()) > MAX_FILE_SIZE:
        return 'File too large', 400
    file.seek(0)

    # Sanitize filename
    filename = secure_filename(file.filename)

    # Save to secure location (outside web root)
    file.save(os.path.join('/secure/uploads', filename))

    return 'File uploaded', 200
```

## Security Checklist

Before deploying code, verify:

- [ ] No hardcoded secrets or credentials
- [ ] All user input is validated and sanitized
- [ ] Parameterized queries used for database access
- [ ] Passwords are properly hashed (bcrypt, scrypt, or Argon2)
- [ ] HTTPS enforced for all connections
- [ ] Secure headers configured (CSP, HSTS, etc.)
- [ ] Authentication and authorization properly implemented
- [ ] Session management is secure
- [ ] File uploads are validated and sanitized
- [ ] Rate limiting implemented for sensitive endpoints
- [ ] CSRF protection enabled
- [ ] Error messages don't leak sensitive information
- [ ] Security events are logged
- [ ] Dependencies are up-to-date and scanned for vulnerabilities
- [ ] Sensitive data is encrypted at rest
- [ ] Principle of least privilege applied
- [ ] Debug mode disabled in production

## Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [CWE Top 25](https://cwe.mitre.org/top25/)
- [Security Headers](https://securityheaders.com/)
