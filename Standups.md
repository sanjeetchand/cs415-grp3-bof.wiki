<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📅 Standup Meeting Notes</h1>
<blockquote>
<p>Daily standup records for the Bank of Fiji project.
<strong>Required by assignment:</strong> Record what each member did, plans to do, and any blockers.
Add a new entry for every meeting session.</p>
</blockquote>
<hr>
<h2>Standup Format</h2>
<pre><code>Date: DD/MM/026
Sprint: Sprint X
Members Present: [list names]

| Member | Yesterday | Today | Blockers |
|--------|-----------|-------|---------|
| Name   | ...       | ...   | None    |
</code></pre>
<hr>
<h2>How to Add a New Standup</h2>
<ol>
<li>Open this Wiki page and click <strong>Edit</strong></li>
<li>Copy the template below</li>
<li>Paste it at the <strong>top</strong> of the Standup Entries section (newest first)</li>
<li>Fill in each member's update</li>
<li>Save the page</li>
</ol>
<hr>
<h2>Standup Template (Copy This)</h2>
<pre><code class="language-markdown">---

### Standup — DD/MM/2026
**Sprint:** Sprint X (Week X)
**Present:** Member A, Member B, Member C, Member D

| Member | What I did yesterday | What I'm doing today | Blockers |
|--------|---------------------|---------------------|---------|
| Member A (PM) | | | |
| Member B (Backend 1) | | | |
| Member C (Backend 2) | | | |
| Member D (Frontend) | | | |

**Notes / Decisions:**
&gt;
</code></pre>
<hr>
<h2>Standup Entries</h2>
<p><em>(Newest first — add new entries above this line)</em></p>
<hr>
<h3>Standup — [DATE]/03/2026</h3>
<p><strong>Sprint:</strong> Sprint 1 (Week 1)
<strong>Present:</strong> Member A, Member B, Member C, Member D</p>

Member | What I did yesterday | What I'm doing today | Blockers
-- | -- | -- | --
Member A (PM) | Set up GitHub repo, created Projects board, added all issues | Setting up Wiki pages, linking issues to epics | None
Member B (Backend 1) | Initialised backend project structure, designed DB schema | Implementing POST /api/auth/register endpoint | Need to confirm DB choice (PostgreSQL vs MySQL)
Member C (Backend 2) | Reviewed assignment spec and architecture diagram | Implementing POST /api/auth/login with JWT | None
Member D (Frontend) | Set up frontend project (React/Vue) | Building registration page and connecting to register API | Waiting for Member B to finish register endpoint


<p><strong>Notes / Decisions:</strong></p>
<blockquote>
<ul>
<li>Agreed to use PostgreSQL for database</li>
<li>OTP threshold set at $500 for transfers</li>
<li>Mock SMS (console log) for Sprint 1 and 2, real Twilio if time permits in Sprint 3</li>
</ul>
</blockquote>
<hr>
<p><em>Add more standup entries above this line as the project progresses.</em>
<em>Target: at least 2 standups per sprint = minimum 6 total entries.</em></p></body></html><!--EndFragment-->
</body>
</html>