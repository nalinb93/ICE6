## MedicaidExpress static prototype

This is a static multi-page prototype that recreates the dashboard and navigation for a Medicaid/QHP eligibility app.

### Pages / URLs
- `/index.html` — Dashboard (Welcome, Next steps, Overview)
- `/applications.html` — My Applications
- `/applications/start.html` — Start Application flow placeholder
- `/eligibility-results.html` — My Eligibility Results
- `/enrollments.html` — My Enrollments
- `/delegates.html` — My Delegates
- `/tickets.html` — My Tickets
- `/inbox.html` — My Inbox
- `/profile.html` — My Profile
- `/preferences.html` — My Preferences
- `/help.html` — Help & Support
- `/privacy.html` — Privacy policy

### Run locally
Any static server will work. For example with Python:

```bash
cd /workspace
python3 -m http.server 8080
# Open http://localhost:8080/index.html
```

Or with Node.js:

```bash
npx --yes serve -s . -l 8080
# Open http://localhost:8080/index.html
```

### Next steps
Upload additional screen designs; we will implement each view and link them to these routes, then progressively enhance with a SPA when needed.
