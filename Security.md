<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Security</h1>
<p>Whisker is built with security as a core requirement, not a bolt-on. Here's what's included.</p>
<h2>SQL Injection</h2>
<p>100% PDO prepared statements across the entire codebase. No raw SQL concatenation anywhere. The <code>Database::exec()</code> method exists for the installer only — no user input ever reaches it.</p>
<h2>Cross-Site Scripting (XSS)</h2>
<p>All output in views is escaped via <code>View::e()</code> which wraps <code>htmlspecialchars($value, ENT_QUOTES, 'UTF-8')</code>. JavaScript uses a matching <code>esc()</code> helper.</p>
<h2>CSRF Protection</h2>
<p>Per-session CSRF tokens verified on every state-changing request. 62 <code>verifyCsrf</code> calls across all controllers covering all admin actions, customer forms, contact form, ticket submissions, reviews, questions, and refunds.</p>
<h2>Rate Limiting</h2>
<p>File-based rate limiter (<code>core/RateLimiter.php</code>) protects against brute force attacks:</p>

Endpoint | Limit
-- | --
Customer login | 5 attempts / 15 minutes per IP
Admin login | 5 attempts / 15 minutes per IP
Registration | 3 per IP per hour
Forgot password | 3 per email/hr + 10 per IP/hr
Contact form | 5 per IP per hour
Chatbot tickets | 3 per session per hour
Coupon attempts | 10 per session per hour


<p>Rate limit files are stored in <code>storage/cache/ratelimit/</code>. To reset a lockout, delete the <code>.json</code> files in that directory.</p>
<h2>Session Security</h2>
<ul>
<li>15-minute inactivity timeout</li>
<li>IP + User-Agent fingerprinting (per-installation salt)</li>
<li>Session ID regenerated on login</li>
<li>Secure cookie flags (httponly, SameSite)</li>
<li>Full session destruction on logout</li>
</ul>
<h2>Password Storage</h2>
<p><code>password_hash()</code> with <code>PASSWORD_BCRYPT</code> at cost factor 12 for both admin and customer accounts. Customer passwords require at least 1 number.</p>
<h2>Payment Webhook Security</h2>
<p>All payment gateways verify webhook signatures:</p>
<ul>
<li><strong>Razorpay</strong> — <code>X-Razorpay-Signature</code> HMAC verification</li>
<li><strong>Stripe</strong> — <code>Stripe-Signature</code> with timestamp-based replay protection</li>
<li><strong>NOWPayments</strong> — <code>X-Nowpayments-Sig</code> HMAC verification</li>
</ul>
<p>Payment idempotency prevents duplicate webhook processing. Amount verification checks that the paid amount matches the order total.</p>
<h2>Upload Security</h2>
<ul>
<li>Extension whitelist: jpg, jpeg, png, webp, gif only</li>
<li>MIME type validation via <code>mime_content_type()</code> and <code>finfo</code></li>
<li>GD re-encoding on all uploads — strips embedded payloads (polyglot attack prevention)</li>
<li>PHP execution blocked in uploads directory (<code>.htaccess</code> with RewriteRule + dedicated <code>storage/uploads/.htaccess</code>)</li>
<li>Blocks <code>.php</code>, <code>.phtml</code>, <code>.php3-7</code>, <code>.phar</code>, <code>.shtml</code> extensions</li>
</ul>
<h2>Paths Blocked From the Web</h2>
<p>The shipped <code>.htaccess</code> refuses requests for anything that is not part of a running shop:</p>
<ul>
<li><code>app/</code>, <code>core/</code>, <code>config/</code>, <code>views/</code>, <code>sql/</code>, <code>storage/logs/</code>, <code>storage/cache/</code></li>
<li><code>tests/</code>, <code>vendor/</code>, <code>node_modules/</code> — present in development checkouts and in a release unpacked whole</li>
<li><code>.git</code> and <code>.github/</code> — a repository left in place would otherwise expose its full history. The hidden-file rule does not cover these on its own, because it matches a file's own name and <code>.git/config</code> is called <code>config</code></li>
<li>Files ending <code>.env</code>, <code>.sql</code>, <code>.sh</code>, <code>.lock</code>, <code>.log</code>, <code>.md</code>, <code>.json</code></li>
</ul>
<p>The installer writes the same rules when it generates an <code>.htaccess</code>, so a shop installed onto a server without one is not left less protected.</p>
<h2>Private Files Check</h2>
<p><code>.htaccess</code> only works where the server reads it. nginx never does, and Apache ignores it under <code>AllowOverride None</code>. On such a server the rules above do not apply, and files such as the configuration sample and the database schema can be downloaded by anyone.</p>
<p>The installer's first step and the admin dashboard ask your own server for four files it must refuse: <code>app/version.php</code>, <code>config/config.sample.php</code>, <code>sql/schema.sql</code> and <code>.htaccess</code>. If any of them comes back, a warning shows which, with the fix. The dashboard checks once a week. A server that cannot reach itself, which some hosts block, shows no warning rather than a false one.</p>
<p>The nginx rules that do the same job as <code>.htaccess</code> are in the nginx section of <code>INSTALL.md</code>.</p>
<h2>Duplicate Orders</h2>
<p>Each checkout form carries a token, and the order records it under a unique database index. A second submission carrying the same token is answered with the order that was already placed. The index is what enforces this, so two requests arriving simultaneously cannot both create an order. See <a href="Cart-and-Checkout">Cart &amp; Checkout</a>.</p>
<h2>Security Headers</h2>
<p>Set via <code>.htaccess</code>:</p>
<ul>
<li><code>Content-Security-Policy</code> — restricts scripts/styles/frames to self + payment providers, plus <code>object-src none</code>, <code>base-uri self</code> and <code>frame-ancestors self</code></li>
<li><code>Strict-Transport-Security</code> — HSTS with 1-year max-age</li>
<li><code>X-Frame-Options: SAMEORIGIN</code></li>
<li><code>X-Content-Type-Options: nosniff</code></li>
<li><code>X-XSS-Protection: 1; mode=block</code></li>
<li><code>Referrer-Policy: strict-origin-when-cross-origin</code></li>
<li><code>Permissions-Policy</code> — blocks camera, microphone, geolocation</li>
</ul>
<h2>Installer Security</h2>
<p>The installer locks itself after setup by creating <code>storage/.installed</code>. Any subsequent access to <code>/install</code> is blocked.</p>
<h2>Reporting Vulnerabilities</h2>
<p>If you discover a security issue, please report it privately to <strong>mail@lohit.me</strong>. Do not open a public GitHub issue for security vulnerabilities.</p></body></html><!--EndFragment-->
</body>
</html>