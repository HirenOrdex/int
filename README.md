# 🚀 Backend Developer Interview Prep — 300 Q&A
> **Topics:** Node.js (75) · JavaScript (75) · SQL (75) · MongoDB (75)  
> **Level:** 2–3 years experience | Focused on coding & technical rounds

---

## 📦 SECTION 1 — Node.js (75 Questions)

---

### Q1. What is the Event Loop in Node.js?
**A:** The event loop is the mechanism that allows Node.js to perform non-blocking I/O operations by offloading operations to the OS and picking up their callbacks when they're done.

Order of phases:
```
timers → pending callbacks → idle/prepare → poll → check → close callbacks
```

---

### Q2. What is the difference between `process.nextTick()` and `setImmediate()`?
**A:**
- `process.nextTick()` fires **before** the next event loop iteration (before I/O events).
- `setImmediate()` fires **in the check phase**, after I/O events.

```js
setImmediate(() => console.log('setImmediate'));
process.nextTick(() => console.log('nextTick'));
// Output: nextTick → setImmediate
```

---

### Q3. What is the difference between `require()` and `import`?
**A:**
| Feature | `require` (CommonJS) | `import` (ES Modules) |
|---|---|---|
| Loading | Synchronous | Asynchronous |
| Dynamic | Yes | Partial (`import()`) |
| Tree-shaking | No | Yes |
| Default in Node | Yes | Needs `.mjs` or `"type": "module"` |

---

### Q4. How does Node.js handle concurrency if it's single-threaded?
**A:** Node.js uses the **libuv thread pool** (default 4 threads) for blocking operations (file I/O, DNS, crypto). Network I/O is handled by the OS kernel asynchronously. The main thread only runs JS — it never blocks.

---

### Q5. What are Streams in Node.js? What are the 4 types?
**A:** Streams process data in chunks instead of loading everything in memory.
- **Readable** – source of data (`fs.createReadStream`)
- **Writable** – destination (`fs.createWriteStream`)
- **Duplex** – both readable and writable (TCP socket)
- **Transform** – duplex that modifies data (`zlib.createGzip`)

```js
const fs = require('fs');
fs.createReadStream('input.txt').pipe(fs.createWriteStream('output.txt'));
```

---

### Q6. What is `cluster` module and why use it?
**A:** The `cluster` module lets you fork multiple worker processes sharing the same port, utilizing multi-core CPUs.

```js
const cluster = require('cluster');
const os = require('os');

if (cluster.isMaster) {
  os.cpus().forEach(() => cluster.fork());
} else {
  require('./app'); // each worker runs the server
}
```

---

### Q7. What is middleware in Express.js?
**A:** Middleware is a function with `(req, res, next)` signature that runs during the request-response cycle.

```js
app.use((req, res, next) => {
  console.log(`${req.method} ${req.url}`);
  next(); // pass to next middleware
});
```

---

### Q8. How do you handle errors in Express.js?
**A:** Use a 4-argument middleware at the end of middleware stack.

```js
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({ error: err.message });
});
```
Async errors must be caught and passed with `next(err)`.

---

### Q9. What is the difference between `app.use()` and `app.get()`?
**A:**
- `app.use()` matches **any HTTP method** and matches if the path **starts with** the given pattern.
- `app.get()` matches only **GET** requests with an **exact path match**.

---

### Q10. How do you read environment variables in Node.js?
**A:**
```js
// .env file (with dotenv package)
require('dotenv').config();
const dbUrl = process.env.DB_URL;
```
Never hardcode secrets — always use `.env` + `.gitignore`.

---

### Q11. What is `EventEmitter` in Node.js?
**A:** `EventEmitter` allows objects to emit named events and register listeners.

```js
const { EventEmitter } = require('events');
const emitter = new EventEmitter();

emitter.on('data', (msg) => console.log(msg));
emitter.emit('data', 'Hello World');
```

---

### Q12. What is a Buffer in Node.js?
**A:** Buffer is a fixed-size chunk of memory outside the V8 heap, used to handle binary data (files, TCP streams, crypto).

```js
const buf = Buffer.from('hello', 'utf8');
console.log(buf.toString('hex')); // 68656c6c6f
```

---

### Q13. Explain `async/await` with error handling in Node.js.
**A:**
```js
async function fetchUser(id) {
  try {
    const user = await User.findById(id);
    if (!user) throw new Error('User not found');
    return user;
  } catch (err) {
    throw err; // re-throw or handle
  }
}
```

---

### Q14. How do you implement rate limiting in Express?
**A:** Use `express-rate-limit`:
```js
const rateLimit = require('express-rate-limit');
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100,
  message: 'Too many requests'
});
app.use('/api/', limiter);
```

---

### Q15. How do you validate request body in Express?
**A:** Use `joi` or `express-validator`:
```js
const Joi = require('joi');
const schema = Joi.object({
  email: Joi.string().email().required(),
  password: Joi.string().min(6).required()
});

const { error } = schema.validate(req.body);
if (error) return res.status(400).json({ error: error.details[0].message });
```

---

### Q16. What is JWT and how do you implement authentication with it?
**A:** JWT (JSON Web Token) is a signed token carrying payload data.

```js
const jwt = require('jsonwebtoken');

// Sign
const token = jwt.sign({ userId: user._id }, process.env.JWT_SECRET, { expiresIn: '1h' });

// Verify (middleware)
const decoded = jwt.verify(token, process.env.JWT_SECRET);
```

---

### Q17. What is the difference between `JWT` and `session` based auth?
**A:**
| | JWT | Session |
|---|---|---|
| Storage | Client (localStorage/cookie) | Server (DB/memory) |
| Stateless | Yes | No |
| Scalability | Better (no shared state) | Needs sticky sessions or Redis |
| Revocation | Hard (need blacklist) | Easy (delete session) |

---

### Q18. How do you implement refresh tokens?
**A:**
1. Issue short-lived access token (15min) + long-lived refresh token (7 days).
2. Store refresh token in `httpOnly` cookie or DB.
3. On expiry, client hits `/refresh` endpoint — verify refresh token, issue new access token.

---

### Q19. What is CORS and how do you configure it in Express?
**A:**
```js
const cors = require('cors');
app.use(cors({
  origin: ['https://myfrontend.com'],
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  credentials: true
}));
```
CORS is enforced by **browsers**, not the server — it prevents cross-origin JS requests.

---

### Q20. How do you implement file upload in Node.js?
**A:** Use `multer`:
```js
const multer = require('multer');
const upload = multer({ dest: 'uploads/', limits: { fileSize: 5 * 1024 * 1024 } });

app.post('/upload', upload.single('file'), (req, res) => {
  res.json({ filename: req.file.filename });
});
```

---

### Q21. What is the `child_process` module?
**A:** It spawns OS-level processes from Node.js.
```js
const { exec, spawn } = require('child_process');
exec('ls -la', (err, stdout) => console.log(stdout));
// spawn is preferred for large output (streams)
```

---

### Q22. How do you implement caching with Redis in Node.js?
**A:**
```js
const redis = require('ioredis');
const client = new redis();

async function getUser(id) {
  const cached = await client.get(`user:${id}`);
  if (cached) return JSON.parse(cached);

  const user = await User.findById(id);
  await client.setex(`user:${id}`, 3600, JSON.stringify(user)); // TTL 1hr
  return user;
}
```

---

### Q23. What is `helmet` in Express and why use it?
**A:** `helmet` sets security-related HTTP headers automatically.
```js
const helmet = require('helmet');
app.use(helmet());
// Sets: X-Content-Type-Options, X-Frame-Options, CSP, etc.
```

---

### Q24. Explain the `worker_threads` module.
**A:** Unlike `cluster`, worker threads share memory (via `SharedArrayBuffer`) and are suited for **CPU-intensive tasks** without creating separate processes.

```js
const { Worker } = require('worker_threads');
const worker = new Worker('./heavy-task.js');
worker.on('message', result => console.log(result));
```

---

### Q25. How do you gracefully shut down a Node.js server?
**A:**
```js
process.on('SIGTERM', async () => {
  console.log('Shutting down...');
  await server.close(); // stop accepting new connections
  await db.disconnect();
  process.exit(0);
});
```

---

### Q26. What is the difference between `PUT` and `PATCH`?
**A:**
- `PUT` — **replaces** the entire resource.
- `PATCH` — **partially updates** specific fields of a resource.

---

### Q27. How do you implement pagination in a REST API?
**A:**
```js
// Offset-based
app.get('/users', async (req, res) => {
  const page = parseInt(req.query.page) || 1;
  const limit = parseInt(req.query.limit) || 10;
  const skip = (page - 1) * limit;
  const users = await User.find().skip(skip).limit(limit);
  const total = await User.countDocuments();
  res.json({ users, total, page, totalPages: Math.ceil(total / limit) });
});
```

---

### Q28. What is `morgan` used for?
**A:** `morgan` is an HTTP request logger middleware for Express.
```js
const morgan = require('morgan');
app.use(morgan('combined')); // Apache-style logs
```

---

### Q29. How do you handle promise rejections globally?
**A:**
```js
process.on('unhandledRejection', (reason, promise) => {
  console.error('Unhandled Rejection:', reason);
  process.exit(1); // fail fast
});
```

---

### Q30. What is the difference between `path.join()` and `path.resolve()`?
**A:**
- `path.join()` — concatenates segments with OS separator.
- `path.resolve()` — resolves to an **absolute path** from the process working directory.

```js
path.join('/foo', 'bar')    // /foo/bar
path.resolve('foo', 'bar')  // /current/cwd/foo/bar
```

---

### Q31. How do you implement input sanitization to prevent XSS?
**A:** Use `express-validator` or `sanitize-html`:
```js
const { body, validationResult } = require('express-validator');
app.post('/comment', body('text').escape(), (req, res) => {
  const errors = validationResult(req);
  if (!errors.isEmpty()) return res.status(400).json(errors.array());
});
```

---

### Q32. What is `__dirname` and `__filename`?
**A:**
- `__dirname` — absolute path of the **directory** of the current module.
- `__filename` — absolute path of the **current file**.

(Not available in ES Modules — use `import.meta.url` instead.)

---

### Q33. How do you connect to PostgreSQL in Node.js?
**A:** Using `pg` (node-postgres):
```js
const { Pool } = require('pg');
const pool = new Pool({ connectionString: process.env.DATABASE_URL });

const result = await pool.query('SELECT * FROM users WHERE id = $1', [userId]);
```

---

### Q34. What is connection pooling and why is it important?
**A:** Connection pooling reuses a set of existing DB connections instead of creating a new one per request. This reduces latency and prevents exhausting DB connections under load.

---

### Q35. How do you prevent SQL injection in Node.js?
**A:** Always use **parameterized queries**, never string interpolation:
```js
// ❌ NEVER
pool.query(`SELECT * FROM users WHERE id = ${req.params.id}`);

// ✅ CORRECT
pool.query('SELECT * FROM users WHERE id = $1', [req.params.id]);
```

---

### Q36. What is `pm2` and why use it in production?
**A:** PM2 is a process manager for Node.js apps. It auto-restarts on crash, handles clustering, provides log management, and supports zero-downtime reload.

```bash
pm2 start app.js -i max  # start with cluster mode
pm2 save && pm2 startup  # persist on reboot
```

---

### Q37. Explain the difference between `fs.readFile()` and `fs.createReadStream()`.
**A:**
- `readFile()` — loads the **entire file** into memory before callback.
- `createReadStream()` — processes file in **chunks** (streaming). Better for large files.

---

### Q38. How do you implement a simple pub/sub with Redis in Node.js?
**A:**
```js
// Publisher
const pub = new Redis();
pub.publish('channel', JSON.stringify({ event: 'userSignup', userId: 1 }));

// Subscriber
const sub = new Redis();
sub.subscribe('channel');
sub.on('message', (ch, msg) => console.log(JSON.parse(msg)));
```

---

### Q39. What is the purpose of `app.use(express.json())`?
**A:** It's body-parser middleware that parses incoming requests with JSON payloads and populates `req.body`.

---

### Q40. How do you structure a large Node.js/Express project?
**A:**
```
src/
├── routes/
├── controllers/
├── services/
├── models/
├── middlewares/
├── utils/
├── config/
└── app.js
```
Controllers handle request/response, services contain business logic, models handle DB — separation of concerns.

---

### Q41. What is `bcrypt` used for?
**A:** Hashing passwords. Always salt + hash, never store plain or MD5.

```js
const bcrypt = require('bcrypt');
const hash = await bcrypt.hash(password, 10); // 10 salt rounds
const match = await bcrypt.compare(inputPassword, hash);
```

---

### Q42. What is a memory leak in Node.js? How do you detect it?
**A:** Memory leak = memory that's allocated but never freed. Common causes: global variables holding large objects, uncleaned event listeners, unresolved promises.

Detection: `node --inspect`, Chrome DevTools heap snapshots, `clinic.js`.

---

### Q43. How do you implement logging in production Node.js?
**A:** Use `winston` or `pino`:
```js
const winston = require('winston');
const logger = winston.createLogger({
  level: 'info',
  format: winston.format.json(),
  transports: [new winston.transports.File({ filename: 'app.log' })]
});
logger.info('Server started', { port: 3000 });
```

---

### Q44. What is the `crypto` module used for?
**A:** Built-in module for hashing, encryption, HMAC, random bytes.

```js
const crypto = require('crypto');
const token = crypto.randomBytes(32).toString('hex'); // secure token
const hash = crypto.createHash('sha256').update(data).digest('hex');
```

---

### Q45. How do you implement webhook verification (e.g., Stripe)?
**A:**
```js
const stripe = require('stripe')(process.env.STRIPE_SECRET);
app.post('/webhook', express.raw({ type: 'application/json' }), (req, res) => {
  const sig = req.headers['stripe-signature'];
  const event = stripe.webhooks.constructEvent(req.body, sig, process.env.WEBHOOK_SECRET);
  // handle event
});
```
Raw body (not parsed JSON) is required for signature verification.

---

### Q46. What is `express-async-errors`?
**A:** A tiny package that patches Express to automatically forward async errors to the error handler, without needing explicit `try/catch` + `next(err)` in every route.

---

### Q47. What is `knex.js`?
**A:** Knex is a SQL query builder for Node.js supporting PostgreSQL, MySQL, SQLite. It also handles migrations and seeds.

```js
const users = await knex('users').where({ active: true }).orderBy('created_at', 'desc').limit(10);
```

---

### Q48. What is the difference between `PATCH /users/:id` and updating via `PUT`?
**A:** `PUT` replaces the full record (missing fields become null/default). `PATCH` updates only provided fields — safer for partial updates.

---

### Q49. How do you implement role-based access control (RBAC)?
**A:**
```js
const authorize = (...roles) => (req, res, next) => {
  if (!roles.includes(req.user.role)) {
    return res.status(403).json({ error: 'Forbidden' });
  }
  next();
};

app.delete('/users/:id', authenticate, authorize('admin'), deleteUser);
```

---

### Q50. What is the purpose of `X-Request-ID` header?
**A:** A unique ID attached to each request for distributed tracing/logging. Generate with `uuid` or `nanoid` in middleware and include in all log entries for that request.

---

### Q51. How do you write unit tests for an Express route?
**A:** Use `jest` + `supertest`:
```js
const request = require('supertest');
const app = require('./app');

test('GET /users returns 200', async () => {
  const res = await request(app).get('/users');
  expect(res.statusCode).toBe(200);
  expect(Array.isArray(res.body)).toBe(true);
});
```

---

### Q52. What is the difference between integration and unit tests?
**A:**
- **Unit**: Tests a single function/module in isolation (mock dependencies).
- **Integration**: Tests multiple modules working together (real DB or test DB).

---

### Q53. How do you mock a database in Jest?
**A:**
```js
jest.mock('../models/User', () => ({
  findById: jest.fn().mockResolvedValue({ id: 1, name: 'Hiren' })
}));
```

---

### Q54. What is OpenAPI/Swagger and how do you add it to Express?
**A:** OpenAPI is a standard for describing REST APIs. Use `swagger-jsdoc` + `swagger-ui-express`:
```js
const swaggerUi = require('swagger-ui-express');
const swaggerSpec = require('./swagger');
app.use('/docs', swaggerUi.serve, swaggerUi.setup(swaggerSpec));
```

---

### Q55. What is `express-validator`?
**A:** Middleware for validating/sanitizing request data using a chain API.
```js
const { check, validationResult } = require('express-validator');
app.post('/register', [
  check('email').isEmail(),
  check('password').isLength({ min: 6 })
], (req, res) => {
  const errors = validationResult(req);
  if (!errors.isEmpty()) return res.status(400).json({ errors: errors.array() });
});
```

---

### Q56. What is a reverse proxy and how does it relate to Node.js?
**A:** A reverse proxy (Nginx/Apache) sits in front of Node.js to handle SSL termination, load balancing, static file serving, and request buffering. Node.js handles only application logic.

---

### Q57. How do you use environment-specific configs in Node.js?
**A:**
```js
// config/index.js
const env = process.env.NODE_ENV || 'development';
const configs = {
  development: { db: 'mongodb://localhost/dev' },
  production:  { db: process.env.MONGO_URI }
};
module.exports = configs[env];
```

---

### Q58. What is `http.createServer()` vs Express?
**A:** `http.createServer()` is the bare Node.js HTTP server. Express is built on top of it, adding routing, middleware, and helpers. For production APIs, always use Express (or Fastify).

---

### Q59. How do you return different HTTP status codes in Express?
**A:**
```js
res.status(201).json({ message: 'Created' });
res.status(400).json({ error: 'Bad Request' });
res.status(404).json({ error: 'Not Found' });
res.status(401).json({ error: 'Unauthorized' });
res.status(403).json({ error: 'Forbidden' });
res.status(500).json({ error: 'Internal Server Error' });
```

---

### Q60. What is `dotenv` and how to use it securely?
**A:** Loads `.env` file into `process.env`. Never commit `.env` to git. Use `.env.example` as a template.

```js
require('dotenv').config({ path: '.env' });
```

---

### Q61. How do you implement soft delete in a REST API?
**A:** Add a `deletedAt` timestamp field. Queries filter `WHERE deleted_at IS NULL`. Routes set `deletedAt = new Date()` instead of actually deleting.

---

### Q62. How does `Promise.all()` differ from `Promise.allSettled()`?
**A:**
- `Promise.all()` — rejects immediately if **any** promise rejects.
- `Promise.allSettled()` — waits for all, returns array of `{ status, value/reason }`.

```js
const [a, b] = await Promise.all([fetchA(), fetchB()]); // fast-fail
const results = await Promise.allSettled([fetchA(), fetchB()]); // always resolves
```

---

### Q63. What is long polling vs WebSockets in Node.js?
**A:**
- **Long polling** — client makes HTTP request, server holds it until data is ready.
- **WebSocket** — persistent bidirectional connection (`ws` or `socket.io`). Better for real-time.

---

### Q64. How do you implement WebSockets in Node.js?
**A:**
```js
const { Server } = require('socket.io');
const io = new Server(httpServer);

io.on('connection', (socket) => {
  socket.on('message', (data) => io.emit('message', data)); // broadcast
  socket.on('disconnect', () => console.log('user left'));
});
```

---

### Q65. What is the `os` module used for?
**A:**
```js
const os = require('os');
os.cpus().length     // number of CPU cores
os.freemem()         // free memory in bytes
os.hostname()        // machine hostname
os.platform()        // 'linux', 'win32', 'darwin'
```

---

### Q66. What is `zlib` used for in Node.js?
**A:** Compression/decompression using gzip/deflate. Used to compress HTTP responses:
```js
const zlib = require('zlib');
app.use(require('compression')()); // gzip all responses
```

---

### Q67. How do you implement a queue with Bull (Redis)?
**A:**
```js
const Queue = require('bull');
const emailQueue = new Queue('email', { redis: { port: 6379 } });

// Add job
emailQueue.add({ to: 'user@example.com', subject: 'Welcome' });

// Process
emailQueue.process(async (job) => {
  await sendEmail(job.data);
});
```

---

### Q68. How do you secure cookies in Express?
**A:**
```js
res.cookie('token', value, {
  httpOnly: true,  // not accessible via JS
  secure: true,    // HTTPS only
  sameSite: 'Strict', // CSRF protection
  maxAge: 3600000
});
```

---

### Q69. What is `compression` middleware?
**A:** Compresses HTTP response bodies (gzip/deflate) to reduce payload size and improve transfer speed.

---

### Q70. What are the common Node.js design patterns?
**A:**
- **Singleton** — shared DB connection instance
- **Factory** — dynamic object creation
- **Middleware** — Express chain pattern
- **Observer** — EventEmitter
- **Repository** — abstract DB layer

---

### Q71. How do you handle circular dependencies in Node.js?
**A:** Circular deps cause empty `{}` exports. Solutions:
1. Refactor to extract shared logic into a third module.
2. Use lazy requires (require inside function).
3. Use dependency injection.

---

### Q72. What is `app.locals` vs `res.locals` in Express?
**A:**
- `app.locals` — available throughout the app's lifetime.
- `res.locals` — scoped to the **current request/response** cycle (used in middleware).

---

### Q73. How do you implement a health check endpoint?
**A:**
```js
app.get('/health', async (req, res) => {
  try {
    await pool.query('SELECT 1'); // DB check
    res.json({ status: 'ok', db: 'connected', uptime: process.uptime() });
  } catch {
    res.status(503).json({ status: 'error', db: 'disconnected' });
  }
});
```

---

### Q74. What is the difference between `next()` and `next(err)` in Express?
**A:**
- `next()` — proceeds to the next **regular** middleware/route.
- `next(err)` — skips to the next **error-handling** middleware (4-arg function).

---

### Q75. How do you implement idempotency in a REST API?
**A:** Use an `Idempotency-Key` header. Store it in Redis/DB with the response. On duplicate key, return cached response instead of processing again. Critical for payment APIs.

---

---

## ⚡ SECTION 2 — JavaScript (75 Questions)

---

### Q1. What is the difference between `var`, `let`, and `const`?
**A:**
| | `var` | `let` | `const` |
|---|---|---|---|
| Scope | Function | Block | Block |
| Hoisting | Yes (undefined) | Yes (TDZ) | Yes (TDZ) |
| Re-declare | Yes | No | No |
| Re-assign | Yes | Yes | No |

---

### Q2. What is a closure?
**A:** A function that remembers its lexical scope even when executed outside of it.

```js
function counter() {
  let count = 0;
  return () => ++count;
}
const inc = counter();
inc(); // 1
inc(); // 2
```

---

### Q3. What is the difference between `==` and `===`?
**A:**
- `==` — loose equality (type coercion): `"5" == 5` → `true`
- `===` — strict equality (no coercion): `"5" === 5` → `false`

Always use `===` in production code.

---

### Q4. What is hoisting?
**A:** JS moves variable and function declarations to the top of their scope before execution.

```js
console.log(x); // undefined (not error)
var x = 5;

hello(); // works! function declaration is fully hoisted
function hello() { return 'hi'; }

// let/const are hoisted but in Temporal Dead Zone (TDZ) — accessing throws ReferenceError
```

---

### Q5. Explain `this` keyword in different contexts.
**A:**
```js
// Global
this === window (browser) / {} (Node module)

// Object method
const obj = { name: 'A', greet() { return this.name; } };

// Arrow function — inherits `this` from enclosing scope
const obj2 = { name: 'B', greet: () => this.name }; // undefined

// Class
class A { method() { return this; } }

// Explicit: call/apply/bind
fn.call(obj, arg1);
fn.apply(obj, [arg1]);
const bound = fn.bind(obj);
```

---

### Q6. What is the prototype chain?
**A:** Every JS object has a `__proto__` pointing to its prototype. Property lookup walks the chain until `null`.

```js
function Animal(name) { this.name = name; }
Animal.prototype.speak = function() { return `${this.name} speaks`; };
const dog = new Animal('Rex');
dog.speak(); // found on prototype
```

---

### Q7. What is the difference between `null` and `undefined`?
**A:**
- `undefined` — variable declared but not assigned (default).
- `null` — intentional absence of a value (explicit).

```js
typeof undefined // 'undefined'
typeof null      // 'object' (historical bug)
null == undefined  // true (loose)
null === undefined // false (strict)
```

---

### Q8. What are Promises? How do you chain them?
**A:**
```js
fetchUser(1)
  .then(user => fetchOrders(user.id))
  .then(orders => console.log(orders))
  .catch(err => console.error(err))
  .finally(() => console.log('done'));
```
A Promise represents an eventual value: `pending` → `fulfilled` or `rejected`.

---

### Q9. What is `async/await`? How does it relate to Promises?
**A:** Syntactic sugar over Promises. `await` pauses async function execution until Promise settles. Under the hood, it's still Promises.

```js
async function loadData() {
  const user = await getUser(); // pauses here
  const posts = await getPosts(user.id);
  return posts;
}
```

---

### Q10. What is event delegation?
**A:** Attaching a single event listener to a parent element to handle events from multiple children (leverages event bubbling).

```js
document.querySelector('#list').addEventListener('click', (e) => {
  if (e.target.matches('li')) console.log(e.target.textContent);
});
```

---

### Q11. What is the difference between `call`, `apply`, and `bind`?
**A:**
```js
function greet(greeting) { return `${greeting}, ${this.name}`; }
const user = { name: 'Hiren' };

greet.call(user, 'Hello');        // invoke immediately, args spread
greet.apply(user, ['Hello']);     // invoke immediately, args as array
const fn = greet.bind(user);      // returns new function, invoke later
fn('Hello');
```

---

### Q12. What are arrow functions? How do they differ from regular functions?
**A:**
- No own `this` (inherits from lexical scope)
- No `arguments` object
- Cannot be used as constructors
- Shorter syntax

```js
const add = (a, b) => a + b;
```

---

### Q13. What is destructuring?
**A:**
```js
// Array
const [a, b, ...rest] = [1, 2, 3, 4];

// Object
const { name, age = 18 } = user;

// Function params
function greet({ name, role = 'user' }) { ... }
```

---

### Q14. What is the spread operator vs rest parameter?
**A:**
```js
// Spread — expand iterable
const merged = [...arr1, ...arr2];
const newObj = { ...obj1, key: 'value' };

// Rest — collect remaining args
function sum(...nums) { return nums.reduce((a, b) => a + b, 0); }
```

---

### Q15. What is `Array.prototype.reduce()`?
**A:**
```js
const sum = [1, 2, 3, 4].reduce((acc, curr) => acc + curr, 0); // 10

// Group by
const grouped = people.reduce((acc, p) => {
  (acc[p.dept] = acc[p.dept] || []).push(p);
  return acc;
}, {});
```

---

### Q16. What is a `Map` vs a plain object?
**A:**
| | `Object` | `Map` |
|---|---|---|
| Key types | String/Symbol only | Any type |
| Order | Not guaranteed (historically) | Insertion order |
| Size | Manual | `.size` |
| Prototype | Has default keys | Clean |

```js
const map = new Map();
map.set(objKey, 'value'); // object as key!
```

---

### Q17. What is a `Set`?
**A:** A collection of **unique** values.

```js
const set = new Set([1, 2, 2, 3]); // {1, 2, 3}
// Remove duplicates from array:
const unique = [...new Set(arr)];
```

---

### Q18. What is the difference between `forEach` and `map`?
**A:**
- `forEach` — iterates, returns `undefined`.
- `map` — returns a **new array** of transformed values.

```js
arr.forEach(x => console.log(x)); // side effect only
const doubled = arr.map(x => x * 2); // new array
```

---

### Q19. What is optional chaining (`?.`)?
**A:** Safely access nested properties without throwing if an intermediate value is `null/undefined`.

```js
const city = user?.address?.city; // undefined if missing, not error
const first = arr?.[0];
const result = obj?.method?.();
```

---

### Q20. What is nullish coalescing (`??`)?
**A:** Returns right side only if left is `null` or `undefined` (not `0`, `false`, `""`).

```js
const port = config.port ?? 3000; // uses 3000 only if port is null/undefined
// vs || which also replaces 0, false, ""
```

---

### Q21. What is a generator function?
**A:**
```js
function* range(start, end) {
  for (let i = start; i <= end; i++) yield i;
}
const gen = range(1, 3);
gen.next(); // { value: 1, done: false }
gen.next(); // { value: 2, done: false }
```
Generators produce lazy sequences and can be paused/resumed.

---

### Q22. What is `Symbol` in JavaScript?
**A:** A primitive that creates a **guaranteed unique** value. Used as object property keys to avoid naming collisions.

```js
const id = Symbol('id');
const obj = { [id]: 123 };
obj[id]; // 123 — not accessible via string key
```

---

### Q23. Explain `WeakMap` and `WeakSet`.
**A:** Like `Map/Set` but keys must be objects, and references are **weak** (eligible for garbage collection). Used for private data or caches without memory leaks.

---

### Q24. What is the difference between shallow and deep copy?
**A:**
```js
// Shallow copy — nested objects still shared
const shallow = { ...obj };
const shallow2 = Object.assign({}, obj);

// Deep copy
const deep = JSON.parse(JSON.stringify(obj)); // loses functions/dates
const deep2 = structuredClone(obj); // modern, handles more types
```

---

### Q25. What is `Object.freeze()` vs `Object.seal()`?
**A:**
- `freeze()` — no add, delete, or modify properties.
- `seal()` — no add or delete, but can **modify** existing properties.

---

### Q26. What is debounce?
**A:** Delays function execution until after a wait period of inactivity.

```js
function debounce(fn, delay) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}
const search = debounce(fetchResults, 300);
```

---

### Q27. What is throttle?
**A:** Limits function execution to at most once per time interval (ignores subsequent calls within window).

```js
function throttle(fn, limit) {
  let last = 0;
  return (...args) => {
    const now = Date.now();
    if (now - last >= limit) { last = now; fn(...args); }
  };
}
```

---

### Q28. What is the Temporal Dead Zone (TDZ)?
**A:** The period between entering a block scope and the point where `let`/`const` is declared. Accessing during TDZ throws `ReferenceError`.

---

### Q29. What is IIFE (Immediately Invoked Function Expression)?
**A:**
```js
(function() {
  const x = 10; // scoped to IIFE, not global
  console.log(x);
})();
// Arrow IIFE
(() => console.log('arrow iife'))();
```
Used to avoid polluting global scope (pre-modules era).

---

### Q30. What is memoization?
**A:** Caching function results based on arguments to avoid redundant computation.

```js
function memoize(fn) {
  const cache = new Map();
  return (...args) => {
    const key = JSON.stringify(args);
    if (cache.has(key)) return cache.get(key);
    const result = fn(...args);
    cache.set(key, result);
    return result;
  };
}
```

---

### Q31. What is currying?
**A:** Transforming a function with multiple args into a chain of single-arg functions.

```js
const add = a => b => a + b;
const add5 = add(5);
add5(3); // 8
```

---

### Q32. What is function composition?
**A:**
```js
const compose = (...fns) => x => fns.reduceRight((v, f) => f(v), x);
const pipe = (...fns) => x => fns.reduce((v, f) => f(v), x);

const process = pipe(trim, toLowerCase, removeSpaces);
process('  Hello World  ');
```

---

### Q33. What are tagged template literals?
**A:**
```js
function highlight(strings, ...values) {
  return strings.reduce((acc, str, i) => acc + str + (values[i] ? `<b>${values[i]}</b>` : ''), '');
}
const result = highlight`Hello ${name}, you have ${count} messages`;
```

---

### Q34. What is `Object.entries()` used for?
**A:**
```js
const obj = { a: 1, b: 2 };
Object.entries(obj).forEach(([key, val]) => console.log(key, val));

// Transform object values:
const doubled = Object.fromEntries(Object.entries(obj).map(([k, v]) => [k, v * 2]));
```

---

### Q35. What is `Array.flat()` and `Array.flatMap()`?
**A:**
```js
[1, [2, [3]]].flat(1);    // [1, 2, [3]]
[1, [2, [3]]].flat(Infinity); // [1, 2, 3]

// flatMap = map + flat(1)
['hello world'].flatMap(s => s.split(' ')); // ['hello', 'world']
```

---

### Q36. What is the difference between `for...in` and `for...of`?
**A:**
- `for...in` — iterates over **enumerable property keys** (including inherited). Use for objects.
- `for...of` — iterates over **iterable values** (arrays, strings, maps, sets). Don't use for objects.

---

### Q37. What is a Proxy object?
**A:**
```js
const handler = {
  get: (target, key) => key in target ? target[key] : `Property ${key} not found`,
  set: (target, key, value) => { if (typeof value !== 'number') throw new TypeError(); target[key] = value; return true; }
};
const obj = new Proxy({}, handler);
```

---

### Q38. What is `Reflect` in JavaScript?
**A:** Provides methods that mirror Proxy traps. Used alongside Proxy to forward operations to the original target.

```js
Reflect.get(target, key);
Reflect.set(target, key, value);
Reflect.has(target, key); // like `in`
```

---

### Q39. What is the difference between synchronous and asynchronous code?
**A:** Synchronous code blocks until complete. Asynchronous code registers a callback/promise and continues execution, returning later to handle the result via the event loop.

---

### Q40. What is `Promise.race()`?
**A:** Resolves/rejects as soon as the **first** promise in the array settles.

```js
const result = await Promise.race([fetch('/api/fast'), timeout(3000)]);
// Used for request timeouts
```

---

### Q41. What is `Promise.any()`?
**A:** Resolves with the **first fulfilled** promise. Only rejects if **all** promises reject (`AggregateError`). Added in ES2021.

---

### Q42. Explain event bubbling and capturing.
**A:**
- **Bubbling** — event propagates from target **up** to root (default).
- **Capturing** — event propagates from root **down** to target (`addEventListener(event, fn, true)`).

`e.stopPropagation()` stops further propagation.

---

### Q43. What is the difference between `Object.create()` and `new`?
**A:**
```js
// new — calls constructor, sets prototype
const obj1 = new Animal('Rex');

// Object.create — sets prototype directly, no constructor call
const obj2 = Object.create(Animal.prototype);
```

---

### Q44. What are getters and setters?
**A:**
```js
class Temperature {
  constructor(celsius) { this._c = celsius; }
  get fahrenheit() { return this._c * 9/5 + 32; }
  set fahrenheit(f) { this._c = (f - 32) * 5/9; }
}
const t = new Temperature(0);
t.fahrenheit; // 32
t.fahrenheit = 212; // sets _c to 100
```

---

### Q45. What is `structuredClone()`?
**A:** Native deep cloning (Node.js 17+, modern browsers). Handles `Date`, `Map`, `Set`, `ArrayBuffer`. Does not handle functions or DOM nodes.

```js
const copy = structuredClone({ date: new Date(), map: new Map([[1, 2]]) });
```

---

### Q46. What is `Array.prototype.findIndex()`?
**A:**
```js
const idx = arr.findIndex(item => item.id === targetId);
if (idx !== -1) arr[idx].status = 'updated';
```

---

### Q47. What is the difference between `some()` and `every()`?
**A:**
- `some()` — returns `true` if **at least one** element passes.
- `every()` — returns `true` if **all** elements pass.

---

### Q48. What are `WeakRef` and `FinalizationRegistry`?
**A:** `WeakRef` holds a weak reference to an object (doesn't prevent GC). `FinalizationRegistry` registers a callback when an object is GC'd. Useful for cache cleanup.

---

### Q49. What is `globalThis`?
**A:** Unified way to access the global object across environments (browser, Node.js, Web Workers), replacing `window`, `global`, or `self`.

---

### Q50. What is the module pattern?
**A:**
```js
const Counter = (() => {
  let _count = 0; // private
  return {
    increment: () => ++_count,
    getCount: () => _count
  };
})();
```

---

### Q51. What is tail call optimization?
**A:** When a function returns the result of another function call directly (tail position), JS engines can reuse the stack frame. Prevents stack overflow in recursive functions.

---

### Q52. What is the difference between `Array.from()` and spread `[...]`?
**A:**
- Both convert iterables to arrays.
- `Array.from()` supports a **map function**: `Array.from({length: 5}, (_, i) => i)` → `[0,1,2,3,4]`
- `Array.from()` works on `NodeList`, `arguments`, `Map`, `Set`.

---

### Q53. What is `queueMicrotask()`?
**A:** Queues a microtask (like Promise `.then`) that runs before the next macrotask (setTimeout). Useful for scheduling high-priority async work.

---

### Q54. What is a microtask vs macrotask?
**A:**
- **Microtasks** (processed before next macrotask): `Promise.then`, `queueMicrotask`, `MutationObserver`
- **Macrotasks**: `setTimeout`, `setInterval`, `setImmediate`, I/O events

---

### Q55. Write a function to flatten a nested array without `flat()`.
**A:**
```js
function flatten(arr) {
  return arr.reduce((acc, val) =>
    Array.isArray(val) ? acc.concat(flatten(val)) : acc.concat(val), []);
}
flatten([1, [2, [3, [4]]]]); // [1, 2, 3, 4]
```

---

### Q56. Write a deep equal function.
**A:**
```js
function deepEqual(a, b) {
  if (a === b) return true;
  if (typeof a !== 'object' || typeof b !== 'object') return false;
  if (a === null || b === null) return false;
  const keysA = Object.keys(a), keysB = Object.keys(b);
  if (keysA.length !== keysB.length) return false;
  return keysA.every(k => deepEqual(a[k], b[k]));
}
```

---

### Q57. What is lazy evaluation?
**A:** Deferring computation until the value is needed. Generators enable lazy sequences:

```js
function* naturals() { let n = 1; while (true) yield n++; }
const gen = naturals();
gen.next().value; // 1
gen.next().value; // 2 — computed on demand
```

---

### Q58. Implement `Array.prototype.map` from scratch.
**A:**
```js
Array.prototype.myMap = function(callback) {
  const result = [];
  for (let i = 0; i < this.length; i++) {
    result.push(callback(this[i], i, this));
  }
  return result;
};
```

---

### Q59. What is the difference between `Object.keys()`, `Object.values()`, `Object.entries()`?
**A:**
```js
const obj = { a: 1, b: 2 };
Object.keys(obj);    // ['a', 'b']
Object.values(obj);  // [1, 2]
Object.entries(obj); // [['a', 1], ['b', 2]]
```
All return own enumerable properties only.

---

### Q60. What is the `in` operator?
**A:** Checks if a property exists in an object **or its prototype chain**.

```js
'toString' in {}      // true (from prototype)
'name' in { name: 'A' } // true
```

---

### Q61. What is `Object.defineProperty()`?
**A:** Defines property with fine-grained control:

```js
Object.defineProperty(obj, 'id', {
  value: 42,
  writable: false,
  enumerable: false,
  configurable: false
});
```

---

### Q62. What are async iterators?
**A:**
```js
async function* readLines(stream) {
  for await (const chunk of stream) yield chunk.toString();
}

for await (const line of readLines(fs.createReadStream('file.txt'))) {
  console.log(line);
}
```

---

### Q63. What is `AbortController`?
**A:** Used to cancel async operations (fetch requests, event listeners).

```js
const controller = new AbortController();
fetch('/api/data', { signal: controller.signal });
controller.abort(); // cancels the fetch
```

---

### Q64. What is `logical assignment`? (`||=`, `&&=`, `??=`)
**A:**
```js
a ||= b;  // a = a || b  — assign if a is falsy
a &&= b;  // a = a && b  — assign if a is truthy
a ??= b;  // a = a ?? b  — assign if a is null/undefined
```

---

### Q65. What is a pure function?
**A:** A function that:
1. Given same inputs, always returns same output.
2. Has no side effects.

```js
const add = (a, b) => a + b; // pure
let count = 0;
const inc = () => ++count; // impure (modifies external state)
```

---

### Q66. What is `Object.assign()`?
**A:** Copies own enumerable properties from one or more sources to a target object (shallow copy).

```js
const result = Object.assign({}, defaults, overrides);
```

---

### Q67. What is the difference between `throw` and `return` in async functions?
**A:** `throw new Error('x')` inside async function causes the returned Promise to **reject**. `return value` causes it to **resolve**.

---

### Q68. What is `Array.prototype.at()`?
**A:** Allows negative indexing (ES2022):

```js
arr.at(-1);  // last element
arr.at(-2);  // second to last
// equivalent to arr[arr.length - 1]
```

---

### Q69. What is `Object.hasOwn()`?
**A:** ES2022 replacement for `obj.hasOwnProperty(key)` — safer because it works even if prototype is null.

```js
Object.hasOwn(obj, 'name'); // true/false
```

---

### Q70. What are private class fields?
**A:**
```js
class User {
  #password; // private field
  constructor(pw) { this.#password = pw; }
  verify(input) { return input === this.#password; }
}
// new User('abc').#password — SyntaxError
```

---

### Q71. What is `Array.prototype.group()` / `Object.groupBy()`?
**A:** (ES2024) Groups array elements by a key function:

```js
const grouped = Object.groupBy(people, p => p.department);
// { engineering: [...], sales: [...] }
```

---

### Q72. What is `String.prototype.replaceAll()`?
**A:**
```js
'a-b-c-d'.replaceAll('-', '_'); // 'a_b_c_d'
// vs replace() which only replaces the first match
```

---

### Q73. What is the difference between `Error` types in JS?
**A:**
- `TypeError` — wrong type operation
- `RangeError` — value out of range
- `ReferenceError` — undefined variable
- `SyntaxError` — invalid syntax
- `URIError` — malformed URI

---

### Q74. What is `eval()` and why should you avoid it?
**A:** Executes a string as JS code. Avoid because: XSS risk, disables optimizations, hard to debug, unexpected scope access.

---

### Q75. What is `with` statement and why is it banned in strict mode?
**A:** `with` adds an object to the scope chain, making code unpredictable and un-optimizable. Banned in strict mode (`'use strict'`). Never use it.

---

---

## 🗄️ SECTION 3 — SQL (75 Questions)

---

### Q1. What is the difference between `WHERE` and `HAVING`?
**A:**
- `WHERE` — filters rows **before** grouping.
- `HAVING` — filters groups **after** `GROUP BY`.

```sql
SELECT dept, COUNT(*) as count
FROM employees
WHERE salary > 30000          -- filters rows first
GROUP BY dept
HAVING COUNT(*) > 5;          -- filters groups
```

---

### Q2. What are the types of JOINs?
**A:**
```sql
INNER JOIN  -- matching rows in both tables
LEFT JOIN   -- all rows from left + matching from right (NULL if no match)
RIGHT JOIN  -- all rows from right + matching from left
FULL OUTER JOIN -- all rows from both, NULL where no match
CROSS JOIN  -- cartesian product (every combination)
SELF JOIN   -- table joined with itself
```

---

### Q3. What is a Primary Key vs Foreign Key?
**A:**
- **Primary Key** — uniquely identifies each row; cannot be NULL.
- **Foreign Key** — a column that references a PK in another table; enforces referential integrity.

---

### Q4. What is normalization? Explain 1NF, 2NF, 3NF.
**A:**
- **1NF** — atomic values, no repeating groups, unique rows.
- **2NF** — 1NF + no partial dependency (non-key attributes depend on full PK).
- **3NF** — 2NF + no transitive dependency (non-key attributes don't depend on other non-key attributes).

---

### Q5. What is an index and how does it work?
**A:** An index is a data structure (B-tree by default) that speeds up reads by reducing full table scans. Trade-off: faster reads, slightly slower writes.

```sql
CREATE INDEX idx_email ON users(email);
```

---

### Q6. What is the difference between clustered and non-clustered index?
**A:**
- **Clustered** — table rows are physically sorted by the indexed column (one per table — usually PK).
- **Non-clustered** — separate structure with pointers to actual rows; multiple allowed per table.

---

### Q7. What is `EXPLAIN` / `EXPLAIN ANALYZE`?
**A:** Shows the query execution plan — index usage, join strategy, row estimates, actual costs. Used for query optimization.

```sql
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'a@b.com';
```

---

### Q8. What is the difference between `TRUNCATE`, `DELETE`, and `DROP`?
**A:**
| | `DELETE` | `TRUNCATE` | `DROP` |
|---|---|---|---|
| Removes | Rows (filtered) | All rows | Entire table |
| WHERE | Yes | No | No |
| Rollback | Yes | Yes (PostgreSQL) | No |
| Triggers | Yes | No | No |
| Resets auto-inc | No | Yes | — |

---

### Q9. What is a transaction? Explain ACID.
**A:**
- **Atomicity** — all or nothing.
- **Consistency** — DB moves from one valid state to another.
- **Isolation** — concurrent transactions don't interfere.
- **Durability** — committed transactions survive crashes.

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT; -- or ROLLBACK on error
```

---

### Q10. What is a subquery? What is a correlated subquery?
**A:**
```sql
-- Subquery (runs once)
SELECT * FROM orders WHERE user_id IN (SELECT id FROM users WHERE country = 'IN');

-- Correlated subquery (runs once per outer row)
SELECT * FROM employees e
WHERE salary > (SELECT AVG(salary) FROM employees WHERE dept = e.dept);
```

---

### Q11. What is a CTE (Common Table Expression)?
**A:**
```sql
WITH active_users AS (
  SELECT * FROM users WHERE status = 'active'
),
recent_orders AS (
  SELECT * FROM orders WHERE created_at > NOW() - INTERVAL '30 days'
)
SELECT au.name, ro.total
FROM active_users au
JOIN recent_orders ro ON au.id = ro.user_id;
```

---

### Q12. What is a window function?
**A:** Performs calculations across a set of rows related to the current row without collapsing them into a group.

```sql
SELECT
  name,
  salary,
  RANK() OVER (PARTITION BY dept ORDER BY salary DESC) as dept_rank,
  SUM(salary) OVER (PARTITION BY dept) as dept_total
FROM employees;
```

---

### Q13. What are `RANK()`, `DENSE_RANK()`, and `ROW_NUMBER()`?
**A:**
- `ROW_NUMBER()` — unique sequential number (no ties).
- `RANK()` — ties get same rank, next rank skips (1,1,3).
- `DENSE_RANK()` — ties get same rank, no skipping (1,1,2).

---

### Q14. How do you find duplicate rows?
**A:**
```sql
SELECT email, COUNT(*) as cnt
FROM users
GROUP BY email
HAVING COUNT(*) > 1;

-- Delete duplicates keeping lowest id
DELETE FROM users WHERE id NOT IN (
  SELECT MIN(id) FROM users GROUP BY email
);
```

---

### Q15. What is the difference between `UNION` and `UNION ALL`?
**A:**
- `UNION` — combines results and **removes duplicates**.
- `UNION ALL` — combines results **including duplicates** (faster, no dedup step).

---

### Q16. How do you do pagination in SQL?
**A:**
```sql
-- Offset-based (simple, less performant for large offsets)
SELECT * FROM products ORDER BY id LIMIT 10 OFFSET 20;

-- Keyset/cursor-based (better performance)
SELECT * FROM products WHERE id > :last_id ORDER BY id LIMIT 10;
```

---

### Q17. What is a view?
**A:** A stored query treated like a virtual table. Doesn't store data (unless materialized).

```sql
CREATE VIEW active_users AS
  SELECT id, name, email FROM users WHERE status = 'active';

SELECT * FROM active_users WHERE email LIKE '%@gmail.com';
```

---

### Q18. What is a materialized view?
**A:** Like a view, but results are **physically stored** and refreshed on demand. Faster to query but data may be stale.

```sql
CREATE MATERIALIZED VIEW sales_summary AS
  SELECT product_id, SUM(qty) FROM sales GROUP BY product_id;

REFRESH MATERIALIZED VIEW sales_summary;
```

---

### Q19. What is a stored procedure vs a function?
**A:**
- **Stored Procedure** — can perform DML, DDL, use transactions, may not return a value. Called with `CALL`.
- **Function** — must return a value, can be used in SELECT, typically no side effects.

---

### Q20. What is a trigger?
**A:** Auto-executes a function before/after INSERT, UPDATE, DELETE on a table.

```sql
CREATE TRIGGER update_timestamp
BEFORE UPDATE ON users
FOR EACH ROW EXECUTE FUNCTION set_updated_at();
```

---

### Q21. What is the difference between `CHAR` and `VARCHAR`?
**A:**
- `CHAR(n)` — fixed-length, always pads to n chars. Faster for fixed-size data.
- `VARCHAR(n)` — variable-length up to n. More space-efficient for varied data.

---

### Q22. What is a `NULL` value and how do you handle it in SQL?
**A:** NULL means unknown/missing value. Use `IS NULL` / `IS NOT NULL`. Use `COALESCE(val, default)` to substitute.

```sql
SELECT COALESCE(phone, 'N/A') FROM users;
SELECT * FROM users WHERE deleted_at IS NULL;
```

---

### Q23. What is a composite index?
**A:** An index on multiple columns. Column order matters — effective when queries filter on the **leftmost** columns.

```sql
CREATE INDEX idx_user_status ON orders(user_id, status);
-- Efficient: WHERE user_id = 1 AND status = 'pending'
-- Less efficient: WHERE status = 'pending' (skips user_id)
```

---

### Q24. What is `ON DELETE CASCADE`?
**A:** When a parent row is deleted, all referencing child rows are automatically deleted.

```sql
ALTER TABLE orders
ADD CONSTRAINT fk_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE;
```

---

### Q25. How do you write a self join?
**A:**
```sql
-- Find employees and their managers
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
```

---

### Q26. What is the `CASE` expression?
**A:**
```sql
SELECT name,
  CASE
    WHEN salary > 100000 THEN 'Senior'
    WHEN salary > 50000  THEN 'Mid'
    ELSE 'Junior'
  END AS level
FROM employees;
```

---

### Q27. How do you calculate a running total?
**A:**
```sql
SELECT
  date,
  amount,
  SUM(amount) OVER (ORDER BY date) AS running_total
FROM transactions;
```

---

### Q28. What is `LATERAL JOIN` (PostgreSQL)?
**A:** Allows a subquery to reference columns from preceding tables — like a correlated subquery in a FROM clause.

```sql
SELECT u.name, recent.title
FROM users u
LEFT JOIN LATERAL (
  SELECT title FROM posts WHERE user_id = u.id ORDER BY created_at DESC LIMIT 1
) recent ON true;
```

---

### Q29. What is `JSONB` in PostgreSQL?
**A:** Binary JSON column type. Supports indexing and operators for querying JSON data.

```sql
CREATE TABLE settings (id SERIAL, config JSONB);
SELECT * FROM settings WHERE config->>'theme' = 'dark';
CREATE INDEX ON settings USING gin(config); -- GIN index for JSONB
```

---

### Q30. What is a `SERIAL` / `BIGSERIAL` type?
**A:** PostgreSQL auto-increment shorthand. `SERIAL` = `INT + SEQUENCE + DEFAULT`. `BIGSERIAL` = `BIGINT` version.

---

### Q31. How do you find the second highest salary?
**A:**
```sql
-- Method 1: Subquery
SELECT MAX(salary) FROM employees WHERE salary < (SELECT MAX(salary) FROM employees);

-- Method 2: DENSE_RANK
SELECT salary FROM (
  SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) as rnk FROM employees
) t WHERE rnk = 2;
```

---

### Q32. What is `UPSERT` (INSERT ON CONFLICT)?
**A:**
```sql
INSERT INTO users (email, name) VALUES ('a@b.com', 'Hiren')
ON CONFLICT (email) DO UPDATE SET name = EXCLUDED.name, updated_at = NOW();
```

---

### Q33. What is a partial index?
**A:** An index built on a subset of rows matching a condition. Smaller and faster.

```sql
CREATE INDEX idx_active_users ON users(email) WHERE status = 'active';
```

---

### Q34. What is the difference between `EXISTS` and `IN`?
**A:**
- `EXISTS` — stops at first match (short-circuits); better for large subqueries.
- `IN` — evaluates full subquery, then checks membership. Slower for large sets.

```sql
-- Preferred for performance
SELECT * FROM users u WHERE EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);
```

---

### Q35. What are isolation levels?
**A:**
| Level | Dirty Read | Non-repeatable Read | Phantom Read |
|---|---|---|---|
| READ UNCOMMITTED | Yes | Yes | Yes |
| READ COMMITTED | No | Yes | Yes |
| REPEATABLE READ | No | No | Yes |
| SERIALIZABLE | No | No | No |

---

### Q36. What is deadlock? How do you prevent it?
**A:** Two transactions wait for each other's locks. Prevention:
- Always acquire locks in consistent order.
- Use `SELECT ... FOR UPDATE SKIP LOCKED`.
- Keep transactions short.

---

### Q37. How do you copy data between tables?
**A:**
```sql
-- Copy from one table to another
INSERT INTO archive_orders SELECT * FROM orders WHERE created_at < '2023-01-01';

-- Create new table from query
CREATE TABLE top_users AS SELECT * FROM users ORDER BY purchases DESC LIMIT 100;
```

---

### Q38. What is the `RETURNING` clause in PostgreSQL?
**A:**
```sql
INSERT INTO users (name, email) VALUES ('Hiren', 'h@x.com') RETURNING id, created_at;
UPDATE users SET status = 'active' WHERE id = 1 RETURNING *;
DELETE FROM users WHERE id = 1 RETURNING id;
```
Returns affected rows without a separate SELECT — very useful in Node.js.

---

### Q39. What is `pg_stat_activity`?
**A:** A PostgreSQL system view showing running queries, connection info, wait events — used to diagnose slow or blocking queries.

```sql
SELECT pid, query, state, wait_event FROM pg_stat_activity WHERE state = 'active';
```

---

### Q40. How do you add a column with a default value without locking the table (PostgreSQL)?
**A:** In PostgreSQL 11+, `ALTER TABLE ... ADD COLUMN ... DEFAULT value` is instant (no table rewrite). In older versions: add nullable column, backfill in batches, then add constraint.

---

### Q41. What is `GENERATED ALWAYS AS`?
**A:** Computed/generated columns — value is derived from expression, always kept in sync.

```sql
CREATE TABLE products (
  price NUMERIC,
  tax NUMERIC,
  total NUMERIC GENERATED ALWAYS AS (price + tax) STORED
);
```

---

### Q42. What is a recursive CTE?
**A:**
```sql
-- Traverse org hierarchy
WITH RECURSIVE org AS (
  SELECT id, name, manager_id FROM employees WHERE id = 1  -- anchor
  UNION ALL
  SELECT e.id, e.name, e.manager_id
  FROM employees e JOIN org ON e.manager_id = org.id       -- recursive
)
SELECT * FROM org;
```

---

### Q43. How do you pivot rows to columns?
**A:**
```sql
SELECT
  SUM(CASE WHEN month = 'Jan' THEN revenue END) AS jan,
  SUM(CASE WHEN month = 'Feb' THEN revenue END) AS feb
FROM monthly_sales;
-- PostgreSQL also supports crosstab() from tablefunc extension
```

---

### Q44. What is `STRING_AGG()`?
**A:**
```sql
SELECT dept, STRING_AGG(name, ', ' ORDER BY name) AS members
FROM employees
GROUP BY dept;
-- Result: engineering | Alice, Bob, Charlie
```

---

### Q45. What is `ARRAY_AGG()`?
**A:**
```sql
SELECT user_id, ARRAY_AGG(tag ORDER BY tag) AS tags
FROM user_tags GROUP BY user_id;
-- Returns: { user_id: 1, tags: ['backend', 'nodejs'] }
```

---

### Q46. What is `LEAD()` and `LAG()`?
**A:**
```sql
SELECT date, revenue,
  LAG(revenue)  OVER (ORDER BY date) AS prev_month,
  LEAD(revenue) OVER (ORDER BY date) AS next_month
FROM monthly_sales;
```

---

### Q47. What is `NTILE()`?
**A:** Divides rows into n equal buckets and assigns bucket number.

```sql
SELECT name, salary, NTILE(4) OVER (ORDER BY salary) AS quartile FROM employees;
```

---

### Q48. How do you find rows without a match in another table?
**A:**
```sql
-- LEFT JOIN approach
SELECT u.* FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE o.id IS NULL; -- users with no orders

-- NOT EXISTS (often faster)
SELECT * FROM users u WHERE NOT EXISTS (SELECT 1 FROM orders WHERE user_id = u.id);
```

---

### Q49. What is full-text search in PostgreSQL?
**A:**
```sql
ALTER TABLE articles ADD COLUMN search_vector tsvector
  GENERATED ALWAYS AS (to_tsvector('english', title || ' ' || body)) STORED;

CREATE INDEX ON articles USING GIN(search_vector);

SELECT * FROM articles WHERE search_vector @@ to_tsquery('nodejs & backend');
```

---

### Q50. What is `VACUUM` in PostgreSQL?
**A:** Reclaims space from dead tuples (deleted/updated rows). `VACUUM ANALYZE` also updates planner statistics. `AUTOVACUUM` runs automatically.

---

### Q51. What is `n+1 query problem`?
**A:** Occurs when fetching a list (1 query) then making 1 query per item (n queries). Fix: use JOINs or batch queries.

---

### Q52. What is a surrogate key vs natural key?
**A:**
- **Natural key** — real-world attribute (email, SSN). Can change; complicates FKs.
- **Surrogate key** — system-generated (SERIAL, UUID). Stable, preferred for PKs.

---

### Q53. What is the difference between `NOW()` and `CURRENT_TIMESTAMP`?
**A:** In PostgreSQL both return the transaction start timestamp. `clock_timestamp()` returns the actual current time within a transaction.

---

### Q54. What is `INTERVAL` data type?
**A:**
```sql
SELECT NOW() - INTERVAL '30 days'; -- 30 days ago
SELECT created_at + INTERVAL '1 year' AS expiry FROM subscriptions;
```

---

### Q55. How do you generate a series of dates?
**A:**
```sql
SELECT generate_series(
  '2024-01-01'::date,
  '2024-12-31'::date,
  '1 month'::interval
)::date AS month;
```

---

### Q56. What is `DISTINCT ON` in PostgreSQL?
**A:** Returns one row per unique value of specified columns — the first row per group per ORDER BY.

```sql
-- Latest order per user
SELECT DISTINCT ON (user_id) * FROM orders ORDER BY user_id, created_at DESC;
```

---

### Q57. How do you handle hierarchical data in SQL?
**A:**
- **Adjacency list** — `manager_id` column + recursive CTE.
- **Nested sets** — `lft`/`rgt` values; fast reads, complex writes.
- **Closure table** — separate table of all ancestor-descendant pairs; flexible.

---

### Q58. What are `CHECK` constraints?
**A:**
```sql
ALTER TABLE products ADD CONSTRAINT positive_price CHECK (price > 0);
ALTER TABLE users ADD CONSTRAINT valid_status CHECK (status IN ('active', 'inactive', 'banned'));
```

---

### Q59. What is connection pooling configuration in PostgreSQL?
**A:** Key params: `max_connections` (default 100), `work_mem`, `shared_buffers`. Use PgBouncer for external pooling — supports transaction-mode pooling for high-concurrency APIs.

---

### Q60. What is `EXPLAIN (FORMAT JSON)`?
**A:** Returns query plan as JSON — easier to parse programmatically.

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON) SELECT * FROM users WHERE email = 'a@b.com';
```
Look for `Seq Scan` vs `Index Scan`, high `rows` vs `actual rows` discrepancy.

---

### Q61. What is `pg_indexes`?
**A:** System catalog view to list all indexes.

```sql
SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 'users';
```

---

### Q62. What is a covering index?
**A:** An index that includes all columns needed by a query, so the DB can answer from the index alone without fetching the actual row (index-only scan).

```sql
CREATE INDEX idx_covering ON orders(user_id) INCLUDE (status, total);
```

---

### Q63. How do you do batch INSERT efficiently?
**A:**
```sql
-- PostgreSQL
INSERT INTO tags (name, slug) VALUES
  ('Node.js', 'nodejs'),
  ('MongoDB', 'mongodb'),
  ('SQL', 'sql');

-- In Node.js with pg, use unnest for large batches
INSERT INTO users (name, email)
SELECT unnest($1::text[]), unnest($2::text[])
-- Pass arrays as parameters
```

---

### Q64. What is `FILTER` clause in aggregate functions?
**A:**
```sql
SELECT
  COUNT(*) FILTER (WHERE status = 'active') AS active_count,
  COUNT(*) FILTER (WHERE status = 'inactive') AS inactive_count
FROM users;
```

---

### Q65. What is a foreign data wrapper (FDW)?
**A:** PostgreSQL feature to query external data sources (another PG, MySQL, CSV, Redis) as if they were tables.

---

### Q66. What is `SKIP LOCKED` used for?
**A:** Skips rows that are already locked — used for building job queues in PostgreSQL.

```sql
SELECT * FROM jobs WHERE status = 'pending'
ORDER BY created_at LIMIT 1
FOR UPDATE SKIP LOCKED;
```

---

### Q67. What is `pg_trgm` extension?
**A:** Provides trigram-based fuzzy text matching and GIN/GIST indexes for `LIKE`/`ILIKE` queries.

```sql
CREATE EXTENSION pg_trgm;
CREATE INDEX ON users USING GIN(name gin_trgm_ops);
SELECT * FROM users WHERE name ILIKE '%hiren%'; -- uses index now
```

---

### Q68. How do you calculate the difference between two dates?
**A:**
```sql
SELECT
  DATEDIFF(day, start_date, end_date) AS days_diff, -- MySQL/SQL Server
  end_date - start_date AS days_diff,                -- PostgreSQL
  AGE(end_date, start_date)                          -- PG interval result
FROM projects;
```

---

### Q69. What is schema migration and why is it important?
**A:** Versioned, ordered scripts that track DB schema changes (add columns, create tables, etc.). Tools: Flyway, Liquibase, Knex migrations. Ensures all environments stay in sync.

---

### Q70. What is `ROW_TO_JSON()` in PostgreSQL?
**A:**
```sql
SELECT ROW_TO_JSON(u) FROM users u WHERE id = 1;
-- Returns entire row as JSON object

SELECT JSON_AGG(ROW_TO_JSON(u)) FROM users u;
-- Returns all rows as JSON array
```

---

### Q71. What is the N+1 fix with a JOIN vs separate query?
**A:**
```sql
-- ❌ N+1: 1 query for users + 1 per user for orders
-- ✅ Fix with JOIN
SELECT u.id, u.name, o.id AS order_id, o.total
FROM users u
LEFT JOIN orders o ON o.user_id = u.id;
```

---

### Q72. What is table partitioning?
**A:** Splitting a large table into smaller physical partitions (by range, list, hash). Improves query performance and maintenance (vacuum, archive).

```sql
CREATE TABLE orders (id BIGINT, created_at DATE, ...)
PARTITION BY RANGE (created_at);

CREATE TABLE orders_2024 PARTITION OF orders
FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');
```

---

### Q73. What is `LOCK TABLE`?
**A:** Explicitly locks a table. Use rarely — usually transactions with row-level locking suffice. `LOCK TABLE orders IN EXCLUSIVE MODE` prevents other writes.

---

### Q74. What is the difference between optimistic and pessimistic locking?
**A:**
- **Pessimistic** — lock row immediately (`SELECT ... FOR UPDATE`).
- **Optimistic** — no lock; check version/timestamp on update; retry on conflict.

```sql
-- Optimistic: version column
UPDATE products SET stock = stock - 1, version = version + 1
WHERE id = 1 AND version = :expected_version;
-- Check rows affected — 0 means conflict
```

---

### Q75. What is `pg_dump` and `pg_restore`?
**A:** CLI tools for PostgreSQL backup and restore.

```bash
pg_dump -h localhost -U postgres mydb > backup.sql
pg_restore -h localhost -U postgres -d mydb backup.dump
```

---

---

## 🍃 SECTION 4 — MongoDB (75 Questions)

---

### Q1. What is MongoDB? How is it different from SQL databases?
**A:** MongoDB is a document-oriented NoSQL database storing JSON-like BSON documents. No fixed schema, no JOINs, horizontal scaling by default. Best for hierarchical/unstructured data.

---

### Q2. What is BSON?
**A:** Binary JSON — MongoDB's internal storage format. Supports more types than JSON: `Date`, `ObjectId`, `Binary`, `Int32`, `Int64`, `Decimal128`.

---

### Q3. What is an `ObjectId`?
**A:** A 12-byte unique identifier: 4-byte timestamp + 5-byte random + 3-byte incrementing counter. Automatically assigned as `_id` if none provided.

```js
ObjectId("507f1f77bcf86cd799439011").getTimestamp() // extracts creation date
```

---

### Q4. What is the difference between `find()` and `findOne()`?
**A:**
- `find()` — returns a **cursor** (all matching documents, lazily fetched).
- `findOne()` — returns the **first** matching document or `null`.

```js
const users = await User.find({ status: 'active' }).limit(10);
const user = await User.findOne({ email: 'h@x.com' });
```

---

### Q5. How do you perform CRUD operations in Mongoose?
**A:**
```js
// Create
const user = await User.create({ name: 'Hiren', email: 'h@x.com' });

// Read
const users = await User.find({ role: 'admin' });

// Update
await User.findByIdAndUpdate(id, { $set: { status: 'active' } }, { new: true });

// Delete
await User.findByIdAndDelete(id);
```

---

### Q6. What is the `$set` operator?
**A:** Updates only the specified fields without replacing the entire document.

```js
db.users.updateOne({ _id: id }, { $set: { name: 'New Name', updatedAt: new Date() } });
```

---

### Q7. What are common MongoDB update operators?
**A:**
```
$set      — set field value
$unset    — remove field
$inc      — increment/decrement number
$push     — append to array
$pull     — remove from array
$addToSet — add to array if not exists
$mul      — multiply field
$rename   — rename field
```

---

### Q8. What is aggregation in MongoDB?
**A:** Aggregation pipeline processes documents through a series of stages.

```js
db.orders.aggregate([
  { $match: { status: 'completed' } },
  { $group: { _id: '$userId', total: { $sum: '$amount' } } },
  { $sort: { total: -1 } },
  { $limit: 10 }
]);
```

---

### Q9. What are common aggregation pipeline stages?
**A:**
```
$match    — filter documents (like WHERE)
$group    — group + aggregate (like GROUP BY)
$project  — reshape documents (like SELECT)
$sort     — sort results
$limit    — limit results
$skip     — skip results
$lookup   — JOIN with another collection
$unwind   — deconstruct array field (one doc per array element)
$addFields — add computed fields
$count    — count documents
$facet    — multiple pipelines in one
```

---

### Q10. What is `$lookup`?
**A:** Left outer join between collections.

```js
db.orders.aggregate([
  {
    $lookup: {
      from: 'users',
      localField: 'userId',
      foreignField: '_id',
      as: 'user'
    }
  }
]);
```

---

### Q11. What is `$unwind`?
**A:** Deconstructs an array field — creates one document per array element.

```js
// Input: { tags: ['nodejs', 'mongodb'] }
// After $unwind: { tags: 'nodejs' }, { tags: 'mongodb' }
db.posts.aggregate([{ $unwind: '$tags' }]);
```

---

### Q12. What is an index in MongoDB?
**A:** Similar to SQL — speeds up queries. Default `_id` index exists on all collections.

```js
db.users.createIndex({ email: 1 }, { unique: true });         // ascending
db.products.createIndex({ price: -1 });                        // descending
db.items.createIndex({ name: 'text' });                        // text search
db.locations.createIndex({ coordinates: '2dsphere' });         // geo
```

---

### Q13. What is a compound index in MongoDB?
**A:**
```js
db.orders.createIndex({ userId: 1, status: 1, createdAt: -1 });
// Efficient for queries filtering by userId, userId+status, or all three
// ESR rule: Equality → Sort → Range
```

---

### Q14. What is the ESR rule for index design?
**A:** **E**quality fields first → **S**ort fields next → **R**ange fields last. This ordering maximizes index efficiency.

---

### Q15. What is `explain()` in MongoDB?
**A:**
```js
db.users.find({ email: 'h@x.com' }).explain('executionStats');
// Check: COLLSCAN vs IXSCAN, nReturned, executionTimeMillis
```

---

### Q16. What is the difference between embedded documents and references?
**A:**
- **Embedded** — nested document within parent. One read, data always consistent. Use when data is accessed together and 1-to-few.
- **Reference** — store `_id` of related doc, use `$lookup` or populate. Use for 1-to-many or many-to-many.

---

### Q17. What is `populate()` in Mongoose?
**A:** Replaces `ObjectId` references with actual documents.

```js
const order = await Order.findById(id).populate('userId', 'name email');
// userId field becomes { name: 'Hiren', email: 'h@x.com' }
```

---

### Q18. What is a Mongoose Schema?
**A:**
```js
const userSchema = new mongoose.Schema({
  name: { type: String, required: true, trim: true },
  email: { type: String, required: true, unique: true, lowercase: true },
  role: { type: String, enum: ['user', 'admin'], default: 'user' },
  createdAt: { type: Date, default: Date.now }
}, { timestamps: true });
```

---

### Q19. What is `timestamps: true` in Mongoose?
**A:** Automatically adds and manages `createdAt` and `updatedAt` fields on every document.

---

### Q20. What is a Mongoose virtual?
**A:** A field that exists on the model but is not stored in MongoDB.

```js
userSchema.virtual('fullName').get(function() {
  return `${this.firstName} ${this.lastName}`;
});
// Must use .toJSON({ virtuals: true }) to include in serialization
```

---

### Q21. What are Mongoose middleware (hooks)?
**A:**
```js
// pre-save: hash password before saving
userSchema.pre('save', async function(next) {
  if (this.isModified('password')) {
    this.password = await bcrypt.hash(this.password, 10);
  }
  next();
});

// post-find
userSchema.post('find', function(docs) { ... });
```

---

### Q22. How do you implement soft delete in MongoDB?
**A:**
```js
// Schema field
deletedAt: { type: Date, default: null }

// Plugin or query middleware to filter
userSchema.pre(/^find/, function(next) {
  this.where({ deletedAt: null });
  next();
});
```

---

### Q23. What is `$expr` in MongoDB queries?
**A:** Allows using aggregation expressions in query operators.

```js
// Find docs where qty > minQty (both fields in same doc)
db.orders.find({ $expr: { $gt: ['$qty', '$minQty'] } });
```

---

### Q24. What is `$elemMatch`?
**A:** Matches documents where an array field contains at least one element matching all specified criteria.

```js
db.students.find({ scores: { $elemMatch: { subject: 'math', score: { $gte: 80 } } } });
```

---

### Q25. What is the `$in` operator?
**A:**
```js
db.users.find({ status: { $in: ['active', 'pending'] } });
// Equivalent to SQL: WHERE status IN ('active', 'pending')
```

---

### Q26. What is `$regex` in MongoDB?
**A:**
```js
db.users.find({ name: { $regex: /^hiren/i } }); // starts with "hiren" (case-insensitive)
// Note: regex queries without anchors are slow — prefer text indexes for full-text search
```

---

### Q27. What is MongoDB Atlas? What is it used for?
**A:** MongoDB's managed cloud database service (on AWS/GCP/Azure). Provides auto-scaling, backups, monitoring, Atlas Search, and Data API without managing infrastructure.

---

### Q28. What is a replica set?
**A:** A group of MongoDB nodes (1 primary + 2+ secondaries) that maintain the same data set for high availability and automatic failover.

---

### Q29. What is sharding in MongoDB?
**A:** Horizontal scaling by distributing data across multiple machines (shards) based on a shard key. Allows handling datasets larger than a single server's capacity.

---

### Q30. What is a shard key? How do you choose a good one?
**A:** The field(s) MongoDB uses to distribute data across shards. Good shard key: high cardinality, evenly distributed, frequently used in queries. Bad: monotonically increasing ID (causes hotspot).

---

### Q31. What is the WiredTiger storage engine?
**A:** MongoDB's default storage engine (since 3.2). Features: document-level concurrency control, compression, in-memory caching. Replaced MMAPv1.

---

### Q32. What is MongoDB's ACID transaction support?
**A:** Since 4.0, multi-document ACID transactions across multiple collections/documents in a replica set. Since 4.2, also across sharded clusters.

```js
const session = await mongoose.startSession();
session.startTransaction();
try {
  await User.findByIdAndUpdate(id1, { $inc: { balance: -100 } }, { session });
  await User.findByIdAndUpdate(id2, { $inc: { balance: +100 } }, { session });
  await session.commitTransaction();
} catch (err) {
  await session.abortTransaction();
  throw err;
} finally {
  session.endSession();
}
```

---

### Q33. What is `$facet` in aggregation?
**A:** Runs multiple independent aggregation pipelines in a single stage — useful for faceted search (filtering + counts simultaneously).

```js
db.products.aggregate([{
  $facet: {
    priceRange: [{ $group: { _id: null, min: { $min: '$price' }, max: { $max: '$price' } } }],
    byCategory: [{ $group: { _id: '$category', count: { $sum: 1 } } }]
  }
}]);
```

---

### Q34. What is `$bucket` and `$bucketAuto`?
**A:** Groups documents into buckets based on value ranges.

```js
db.products.aggregate([{
  $bucket: {
    groupBy: '$price',
    boundaries: [0, 50, 100, 500],
    default: 'Other',
    output: { count: { $sum: 1 }, avgPrice: { $avg: '$price' } }
  }
}]);
```

---

### Q35. What is the `$group` stage `_id: null` pattern?
**A:** Groups all documents together for global aggregations:

```js
db.orders.aggregate([{
  $group: {
    _id: null,
    totalRevenue: { $sum: '$amount' },
    avgOrder: { $avg: '$amount' },
    count: { $sum: 1 }
  }
}]);
```

---

### Q36. What are sparse indexes?
**A:** Index only documents where the indexed field exists. Saves space when many docs lack that field.

```js
db.users.createIndex({ phone: 1 }, { sparse: true });
```

---

### Q37. What is a TTL index?
**A:** Automatically deletes documents after a specified time — ideal for sessions, OTP tokens, logs.

```js
db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 });
```

---

### Q38. What is `$merge` vs `$out` in aggregation?
**A:**
- `$out` — writes entire pipeline output to a collection (replaces it).
- `$merge` — merges results into an existing collection (upsert/update/keep).

---

### Q39. How do you do text search in MongoDB?
**A:**
```js
db.articles.createIndex({ title: 'text', body: 'text' });

db.articles.find(
  { $text: { $search: 'nodejs backend', $caseSensitive: false } },
  { score: { $meta: 'textScore' } }
).sort({ score: { $meta: 'textScore' } });
```

---

### Q40. What is `$graphLookup`?
**A:** Recursive lookup for graph/tree traversal (org charts, social networks).

```js
db.employees.aggregate([{
  $graphLookup: {
    from: 'employees',
    startWith: '$managerId',
    connectFromField: 'managerId',
    connectToField: '_id',
    as: 'reportingHierarchy'
  }
}]);
```

---

### Q41. How do you implement pagination with MongoDB?
**A:**
```js
// Offset-based
const users = await User.find().skip((page-1)*limit).limit(limit);

// Cursor-based (better performance)
const users = await User.find({ _id: { $gt: lastId } }).limit(limit).sort({ _id: 1 });
```

---

### Q42. What is the `lean()` method in Mongoose?
**A:** Returns plain JS objects instead of Mongoose documents — faster and lighter (no Mongoose overhead, virtuals, or methods).

```js
const users = await User.find().lean(); // ~2x faster for read-only queries
```

---

### Q43. What is `select()` / `projection` in Mongoose?
**A:**
```js
// Include only specific fields
const user = await User.findById(id).select('name email -_id');

// Mongoose schema-level
userSchema.methods.toPublic = function() {
  return this.toObject({ transform: (doc, ret) => { delete ret.password; return ret; } });
};
```

---

### Q44. What is `mongoose.connection.readyState`?
**A:** Returns the state: `0` = disconnected, `1` = connected, `2` = connecting, `3` = disconnecting. Use in health check endpoints.

---

### Q45. How do you handle MongoDB connection in Node.js?
**A:**
```js
mongoose.connect(process.env.MONGO_URI, {
  maxPoolSize: 10,
  serverSelectionTimeoutMS: 5000
});

mongoose.connection.on('error', err => logger.error(err));
mongoose.connection.on('connected', () => logger.info('MongoDB connected'));
```

---

### Q46. What is `$cond` in aggregation?
**A:**
```js
{
  $project: {
    discount: {
      $cond: { if: { $gte: ['$qty', 10] }, then: 0.1, else: 0 }
    }
  }
}
```

---

### Q47. What is `$dateToString`?
**A:**
```js
{ $project: { formattedDate: { $dateToString: { format: '%Y-%m-%d', date: '$createdAt' } } } }
```

---

### Q48. What is bulk write in MongoDB?
**A:**
```js
await User.bulkWrite([
  { insertOne: { document: { name: 'A', email: 'a@x.com' } } },
  { updateOne: { filter: { _id: id }, update: { $set: { status: 'active' } } } },
  { deleteOne: { filter: { _id: oldId } } }
]);
```

---

### Q49. What is `$arrayElemAt`?
**A:** Returns element at a specific index in an array.

```js
{ $project: { firstTag: { $arrayElemAt: ['$tags', 0] } } }
```

---

### Q50. What is `$size` in aggregation?
**A:**
```js
{ $project: { tagCount: { $size: '$tags' } } }
// In queries:
db.posts.find({ tags: { $size: 3 } }); // exactly 3 tags
```

---

### Q51. What is change streams in MongoDB?
**A:** Real-time notifications of data changes — like database triggers for apps. Built on the oplog.

```js
const changeStream = User.watch();
changeStream.on('change', (change) => {
  console.log('Change detected:', change.operationType, change.documentKey);
});
```

---

### Q52. What is the oplog?
**A:** The operations log — a special capped collection on the primary that records all write operations. Secondaries replay it to stay in sync. Basis for change streams and replication.

---

### Q53. What is a capped collection?
**A:** A fixed-size collection that overwrites oldest documents when full (ring buffer). Used for logs, audit trails.

```js
db.createCollection('logs', { capped: true, size: 10485760, max: 10000 });
```

---

### Q54. How do you model many-to-many in MongoDB?
**A:**
```js
// Option 1: Array of references (for small sets)
{ _id: userId, tags: [tagId1, tagId2] }

// Option 2: Junction collection (for large sets or extra metadata)
{ userId, tagId, assignedAt }
```

---

### Q55. What is `$setWindowFields`?
**A:** (MongoDB 5.0+) Window functions like SQL's `OVER (PARTITION BY ... ORDER BY ...)`.

```js
{
  $setWindowFields: {
    partitionBy: '$dept',
    sortBy: { salary: -1 },
    output: { rank: { $rank: {} } }
  }
}
```

---

### Q56. What is `findOneAndUpdate()` vs `updateOne()`?
**A:**
- `updateOne()` — modifies document, returns update result (`matchedCount`, `modifiedCount`).
- `findOneAndUpdate()` — returns the actual **document** (before or after update with `new: true`).

---

### Q57. What is `new: true` / `returnDocument: 'after'` option?
**A:** Returns the document **after** modification, not the original. Default is to return the original.

```js
const updated = await User.findByIdAndUpdate(id, { $set: { status: 'active' } }, { new: true });
```

---

### Q58. What is `$push` with `$each` and `$slice`?
**A:**
```js
// Add multiple items, keep only last 5
db.users.updateOne({ _id: id }, {
  $push: { recentActivity: { $each: [newItem], $slice: -5, $sort: { timestamp: 1 } } }
});
```

---

### Q59. What is the `validator` option in Mongoose?
**A:**
```js
email: {
  type: String,
  validate: {
    validator: (v) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v),
    message: props => `${props.value} is not a valid email`
  }
}
```

---

### Q60. What is `runValidators` option?
**A:** By default, Mongoose skips validation on update operations. Pass `runValidators: true` to enforce schema validation on updates.

```js
await User.updateOne({ _id: id }, { $set: { age: -1 } }, { runValidators: true });
```

---

### Q61. What is `Model.countDocuments()` vs `Model.estimatedDocumentCount()`?
**A:**
- `countDocuments()` — accurate count using a query filter.
- `estimatedDocumentCount()` — uses collection metadata, very fast but approximate (ignores filter).

---

### Q62. What is `$nin`?
**A:** "not in" — matches documents where field value is not in the specified array.

```js
db.users.find({ status: { $nin: ['banned', 'deleted'] } });
```

---

### Q63. What is the `unique` index option?
**A:** Prevents duplicate values for an indexed field. Raises `E11000 duplicate key error` on violation.

```js
userSchema.index({ email: 1 }, { unique: true });
```

---

### Q64. What is `$or`, `$and`, `$not`, `$nor`?
**A:**
```js
// $or
db.users.find({ $or: [{ age: { $lt: 18 } }, { role: 'admin' }] });

// $and (useful when combining same field)
db.users.find({ $and: [{ status: 'active' }, { status: { $ne: 'trial' } }] });

// $not
db.users.find({ age: { $not: { $gte: 18 } } });

// $nor — none of the conditions match
db.users.find({ $nor: [{ status: 'banned' }, { status: 'deleted' }] });
```

---

### Q65. What is Atlas Search?
**A:** Full-text search built on Apache Lucene, integrated with MongoDB Atlas. Supports fuzzy matching, autocomplete, filters, highlighting, scoring — all via aggregation `$search` stage.

---

### Q66. How do you implement autocomplete with MongoDB Atlas Search?
**A:**
```js
db.products.aggregate([{
  $search: {
    index: 'products_search',
    autocomplete: { query: 'nod', path: 'name', fuzzy: { maxEdits: 1 } }
  }
}, { $limit: 5 }, { $project: { name: 1, _id: 0 } }]);
```

---

### Q67. What is `$convert` in aggregation?
**A:** Converts values between types.

```js
{ $project: { priceStr: { $convert: { input: '$price', to: 'string' } } } }
// Also: $toString, $toInt, $toDouble, $toDate
```

---

### Q68. What is `db.stats()` and `db.collection.stats()`?
**A:** Returns database/collection statistics: size on disk, document count, index sizes — useful for monitoring and capacity planning.

---

### Q69. What is the difference between `deleteOne()` and `findOneAndDelete()`?
**A:**
- `deleteOne()` — deletes and returns `{ deletedCount }`.
- `findOneAndDelete()` — deletes and **returns the deleted document**.

---

### Q70. What is `$lookup` with pipeline (complex join)?
**A:**
```js
{
  $lookup: {
    from: 'products',
    let: { orderedIds: '$productIds' },
    pipeline: [
      { $match: { $expr: { $in: ['$_id', '$$orderedIds'] } } },
      { $project: { name: 1, price: 1 } }
    ],
    as: 'products'
  }
}
```

---

### Q71. What is `$project` exclusion vs inclusion?
**A:** Cannot mix inclusion and exclusion (except `_id`):

```js
// Include only name and email
{ $project: { name: 1, email: 1 } }

// Exclude password only
{ $project: { password: 0 } }

// _id can always be excluded in inclusion projection
{ $project: { name: 1, _id: 0 } }
```

---

### Q72. What is query selectivity?
**A:** How well a query filter narrows down documents. High selectivity (e.g., unique email lookup) → index is very effective. Low selectivity (e.g., `status: 'active'` with 90% active) → index may be ignored.

---

### Q73. What is `$sample`?
**A:** Returns n random documents from a collection:

```js
db.products.aggregate([{ $sample: { size: 5 } }]);
```

---

### Q74. What is `mongoose-paginate-v2`?
**A:** A Mongoose plugin that adds `.paginate()` method with page/limit/offset support, total count, and metadata.

```js
const result = await User.paginate({ status: 'active' }, { page: 1, limit: 10 });
// result: { docs, totalDocs, limit, page, totalPages, hasNextPage }
```

---

### Q75. What are common MongoDB performance best practices?
**A:**
1. Create indexes for all query patterns (use ESR rule).
2. Use `projection` to return only needed fields.
3. Use `lean()` for read-only Mongoose queries.
4. Avoid `$where` and JavaScript expressions in queries.
5. Use cursor-based pagination for large datasets.
6. Run `explain('executionStats')` to detect COLLSCAN.
7. Keep documents small — avoid large arrays in frequently updated docs.
8. Use capped collections or TTL indexes for time-series data.
9. Monitor with `mongostat`, Atlas Performance Advisor, or Compass.
10. Prefer `$lookup` in aggregation over multiple app-level round trips.

---

## 📌 Quick Revision Cheatsheet

| Topic | Must-Know Concepts |
|---|---|
| **Node.js** | Event loop, Streams, Cluster, JWT, Redis cache, Rate limiting, Graceful shutdown, Worker threads |
| **JavaScript** | Closures, Promises, async/await, Prototype chain, Debounce/Throttle, Proxy, WeakMap |
| **SQL** | JOINs, Window functions, CTEs, Indexes, ACID, Pagination, EXPLAIN, UPSERT |
| **MongoDB** | Aggregation pipeline, $lookup, Indexes (ESR), Transactions, Change streams, lean(), populate() |

---

*Good luck with your interview at Weenggs! 🚀*
