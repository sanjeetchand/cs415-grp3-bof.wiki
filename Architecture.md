<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🏗️ System Architecture</h1>
<blockquote>
<p>Bank of Fiji Online Banking System — REST API + Client-Server Architecture</p>
</blockquote>
<hr>
<h2>Architecture Overview</h2>
<p>The system follows a strict <strong>client-server separation</strong>. The frontend is a completely independent client that communicates with the backend exclusively through REST API calls. This means the web frontend can be replaced by a mobile app in a future assignment without changing a single line of backend code.</p>
<pre><code>┌─────────────────────────────────────────────────────┐
│                  CLIENT LAYER                        │
│         Web Browser (React / Vue / HTML+JS)          │
│  Login | Dashboard | Transfers | Statements | Loans  │
└──────────────────────┬──────────────────────────────┘
                       │ HTTPS · JSON · JWT Bearer Token
┌──────────────────────▼──────────────────────────────┐
│              API GATEWAY / MIDDLEWARE                │
│   Request Router | JWT Auth | Rate Limiter | Logger  │
└──────────────────────┬──────────────────────────────┘
                       │ Validated Request
┌──────────────────────▼──────────────────────────────┐
│            REST API CONTROLLERS LAYER                │
│  AuthController | AccountController | TxController   │
│  StatementController | LoanController | TaxController│
└──────────────────────┬──────────────────────────────┘
                       │ Business Logic Call
┌──────────────────────▼──────────────────────────────┐
│           BUSINESS LOGIC / SERVICE LAYER             │
│  AuthService | AccountService | TransferService      │
│  NotificationService | PDFService | TaxService       │
└──────────────────────┬──────────────────────────────┘
                       │ SQL / ORM Queries
┌──────────────────────▼──────────────────────────────┐
│                   DATA LAYER                         │
│  users | accounts | transactions | scheduled_payments│
│  loans | otp_tokens                                  │
└──────────────────────┬──────────────────────────────┘
                       │ External API Calls
┌──────────────────────▼──────────────────────────────┐
│              EXTERNAL SERVICES                       │
│  SMS Gateway (Twilio) | FRCS API | RBF Rate Feed     │
└─────────────────────────────────────────────────────┘
</code></pre>
<hr>
<h2>Layer Descriptions</h2>
<h3>1. Client Layer (Frontend)</h3>
<ul>
<li>Runs entirely in the browser — separate from the backend</li>
<li>Communicates with backend via <code>fetch</code> / <code>axios</code> HTTP calls</li>
<li>Stores JWT token in memory or sessionStorage</li>
<li>Sends token as <code>Authorization: Bearer &lt;token&gt;</code> header on every request</li>
<li><strong>Key constraint:</strong> No direct database access — everything goes through the API</li>
</ul>
<h3>2. API Gateway / Middleware Layer</h3>

Component | Purpose
-- | --
Request Router | Routes /api/* paths to the correct controller
JWT Middleware | Validates token on every protected route; rejects with 401 if invalid/expired
Rate Limiter | Prevents brute-force attacks on login and OTP endpoints
Error Handler | Returns consistent JSON error format: { success: false, message, code }
Request Logger | Logs method, path, status, response time for audit trail


<hr>
<h2>Key Design Decisions</h2>
<h3>Why Client-Server Separation?</h3>
<p>The assignment explicitly states the web frontend will be <strong>replaced by a mobile app</strong> in a later assignment. By keeping the frontend completely separate and having the backend expose only REST APIs, the mobile client can reuse the entire backend unchanged.</p>
<h3>Why JWT over Sessions?</h3>
<p>JWT tokens are stateless — the server doesn't need to store session data. This makes the backend more scalable and simpler to test with Postman.</p>
<h3>Why ORM over Raw SQL?</h3>
<p>Using an ORM (Sequelize, Prisma, etc.) means the database engine can be swapped (SQLite for dev → PostgreSQL for production) without rewriting business logic.</p>
<h3>Why Atomic Transfers?</h3>
<p>Money transfers must debit one account AND credit another in a single database transaction. If either operation fails, both are rolled back. This prevents money being lost or duplicated.</p>
<hr>
<p><em>Last updated: March 2026</em></p></body></html><!--EndFragment-->
</body>
</html>