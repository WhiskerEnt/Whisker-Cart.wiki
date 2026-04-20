<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Auto-Updater</h1>
<p>Whisker includes a built-in update system starting with v1.1.0. Updates are never forced — the store owner always decides.</p>
<h2>How it works</h2>
<ol>
<li>When you open the admin dashboard, Whisker checks for new versions once every 24 hours.</li>
<li>If a newer version exists, a banner appears with the version number, changelog, and severity level (Normal, Recommended, or Critical).</li>
<li>You choose to update, dismiss for 24 hours, or dismiss for 7 days.</li>
<li>If you click <strong>Update Now</strong>, Whisker creates a backup, downloads the update, verifies integrity, and applies it.</li>
</ol>
<h2>Backup options</h2>
<p>Before every update, a backup is created automatically. You choose the database backup level:</p>

Option | What's saved | Size
-- | -- | --
Schema only (default) | Code files + table structure (CREATE TABLE statements) | Small (~50KB DB portion)
Full dump | Code files + all tables with all data | Larger (estimated size shown)
No backup | Code files only, no database | Smallest


<p>Product images and uploads are never included in backups because updates don't touch those files.</p>
<p>The 3 most recent backups are kept. Older ones are auto-deleted.</p>
<h2>What's protected during updates</h2>
<p>These files are never overwritten:</p>
<ul>
<li><code>config/config.php</code> — your store settings</li>
<li><code>config/database.php</code> — your database credentials</li>
<li><code>storage/.installed</code> — installation lock</li>
<li>Everything in <code>storage/uploads/</code> — product images</li>
</ul>
<p>Your store stays connected to your database regardless of what happens during an update.</p>
<h2>Security</h2>
<ul>
<li>Downloads only allowed from <code>api.lohit.me</code> over HTTPS</li>
<li>SHA256 hash verification on every downloaded ZIP before installation</li>
<li>ZIP Slip protection — every file path in the ZIP is checked for traversal attacks before extraction</li>
<li>CSRF token on the update form</li>
<li>Confirmation dialog before applying</li>
</ul>
<h2>Rollback</h2>
<p>If an update causes problems, the dashboard shows a <strong>Rollback Available</strong> section with your saved backups. Select a backup and click <strong>Restore</strong> to revert.</p>
<p>Rollback restores code files only. It does not auto-restore the database — that's a destructive action that should be done manually. If your backup includes a DB dump, the SQL file (<code>_db_backup.sql</code>) is inside the backup ZIP. Import it via phpMyAdmin if needed.</p>
<h2>Dismissing notifications</h2>
<ul>
<li><strong>Remind Tomorrow</strong> — hides the banner for 24 hours</li>
<li><strong>Dismiss 7 days</strong> — hides it for a week</li>
</ul>
<p>If a newer version is released while you have one dismissed, the new banner appears immediately.</p>
<h2>Disabling update checks</h2>
<p>To disable update checks entirely, add this row to your <code>wk_settings</code> table:</p>
<pre><code class="language-sql">INSERT INTO wk_settings (setting_group, setting_key, setting_value)
VALUES ('general', 'disable_update_check', '1');
</code></pre>
<h2>Can an update break my store?</h2>
<p>The process is designed to fail safely:</p>
<ol>
<li>Backup is created first. If backup fails, update is aborted.</li>
<li>ZIP is downloaded and SHA256 hash is verified. If mismatch, nothing is touched.</li>
<li>ZIP is scanned for path traversal before extraction.</li>
<li>Only then are files copied over.</li>
</ol>
<p>If something goes wrong mid-copy, your backup is already saved. Use Rollback to restore.</p></body></html><!--EndFragment-->
</body>
</html>