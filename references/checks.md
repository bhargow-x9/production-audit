# The 103 checks

## Database and data (1-14)

1. Indexes - query plans inspected; important query patterns indexed; read gain weighed against write and storage cost (not every searched column).
2. N+1 queries - no query per loop iteration; related data fetched in one or two queries.
3. Connection pooling - connection handling suits the runtime and database (pool or managed proxy; serverless and HTTP clients differ).
4. Migrations - every schema change is a versioned script; no manual edits to live tables.
5. Migration rollbacks - a safe undo plan exists for each database change.
6. Backups - automatic daily backups, copies in a separate secure location.
7. Restore test - a backup has been restored onto a test server and verified.
8. Transactions - multi-step writes all succeed or all roll back.
9. Race conditions - two users editing or buying the same item at once cannot corrupt it.
10. Row locking - records are locked while updating balances or inventory.
11. Unique constraints - uniqueness enforced by the database, with normalization and tenancy rules; test concurrent writes, nulls, conflict responses.
12. Foreign keys - related tables linked; no orphaned records.
13. Soft deletes - only where recovery or audit needs it, with a purge schedule; erasure and legal-retention duties honored (deleted_at is not erasure).
14. Pagination - no API response returns thousands of records.

## Performance and infrastructure (15-36)

15. Timezones - instants stored consistently (often UTC); date-only values stay dates; recurring local schedules keep their named time zone.
16. Caching - frequently requested data served from fast memory.
17. Cache invalidation - cache cleared or updated when the underlying data changes.
18. Load testing - heavy traffic simulated; slow and crash points known.
19. Cold starts - wake-up delay of serverless functions or idle containers accounted for.
20. Timeouts - strict limits on all external calls.
21. Retries - failed network calls retried with backoff.
22. Idempotency - a repeated request (double-clicked payment) takes effect once.
23. Queues - heavy tasks queued; user gets an immediate response.
24. Background jobs - email, PDF, video and other slow work off the request thread.
25. Dead letter queues - repeatedly failing jobs captured for inspection and replay.
26. Cron jobs - recurring tasks scheduled, and a missed or failed run is noticed.
27. Webhooks - third-party events (payments, auth) received.
28. Webhook retries - duplicate and delayed webhooks handled safely.
29. Debouncing - rapid repeated actions (search typing) wait for a pause.
30. Autoscaling - capacity grows on spikes and shrinks when quiet.
31. CDN - images, CSS and JS served from edge servers.
32. Image optimization - images compressed, modern formats (WebP).
33. Bundle size - unused libraries removed, heavy pages lazy-loaded.
34. Error tracking - crashes captured with stack traces (e.g. Sentry).
35. Structured logs - JSON logs with user and request IDs.
36. Uptime monitoring - pinged every minute from outside.

## Reliability and system management (37-47)

37. Alerts - notification when error rates spike or memory runs out.
38. Health checks - lightweight endpoint verifying app and database are ready.
39. Error boundaries - one crashed UI component does not blank the page.
40. Error pages - helpful 404 and 500 pages; no raw stack traces.
41. Status page - public page showing live status during outages and maintenance.
42. Rollbacks - previous version restorable in one click.
43. Feature flags - new features can roll out gradually or be turned off without redeploying.
44. Kill switches - expensive or failing features can be disabled instantly.
45. Circuit breakers - calls to a broken third party stop temporarily; app fails fast.
46. Fallbacks - cached or default data keeps core features usable when a service fails.
47. Postmortems - blameless write-up after every outage.

## Security (48-58)

48. Input validation - all input validated and sanitized on the backend.
49. SQL injection - parameterized queries or ORM only.
50. XSS - user text escaped before rendering as HTML.
51. CSRF - state-changing actions protected by CSRF tokens and SameSite cookies.
52. CORS - only allowed domains can call the API.
53. SSRF - user-supplied URLs cannot reach cloud metadata or private network addresses.
54. Password hashing - bcrypt or Argon2; never plain text.
55. Session expiry - sessions expire; users can log out of all devices.
56. Token rotation - tokens refreshed regularly; compromised ones revoked at once.
57. OAuth scopes - only the minimum permissions requested.
58. 2FA - two-factor available for user and admin accounts.

## Deployment and development workflow (59-75)

59. Webhook signatures - incoming webhooks cryptographically verified.
60. Upload limits - file size and type restricted.
61. Dependency updates - packages and frameworks patched promptly.
62. Least privilege - each service, API key and person has only needed permissions.
63. Git branches - main protected; features built on branches.
64. Code review - another developer reviews pull requests before merge.
65. Tests - unit and integration tests for critical flows (signup, checkout, auth).
66. CI/CD - tests and deploys automated on every push.
67. Staging - releases tested in an environment mirroring production.
68. Dev vs prod - databases, API keys and storage buckets fully separate.
69. Preview deploys - temporary URL per pull request.
70. Seed data - sample data scripts for developers and test environments.
71. Versioning - clear version numbers for releases and APIs.
72. Changelogs - readable log of each release.
73. Infrastructure as code - servers, networks and cloud resources defined in files.
74. DNS - records correct; TTL lowered before migrations.
75. SSL renewal - HTTPS certificates renew automatically.

## Email, payments and billing (76-83)

76. Email authentication - SPF, DKIM and DMARC records set.
77. Payment webhooks - subscription status updated from verified webhooks, not frontend redirects.
78. Failed payments - retries, user alerts, clear grace period.
79. Refunds - full and partial; paid access revoked when needed.
80. Proration - fair charges or credits on mid-month plan changes.
81. Sales tax and VAT - GST, VAT and sales tax calculated by customer location.
82. Invoices - compliant PDF invoice or receipt for every transaction.
83. Usage limits - plan quotas (calls, seats, storage) enforced.

## User data and privacy (84-90)

84. Account deletion - users can delete accounts; personal data cleaned across systems.
85. Data export - users can download their personal data.
86. Privacy policy - Privacy Policy and Terms published before collecting info.
87. Cookie consent - permission before non-essential cookies, where required.
88. Analytics - funnels and drop-offs tracked without leaking personal data.
89. Accessibility - keyboard navigation, readable contrast, screen-reader labels.
90. SEO basics - titles, meta descriptions, Open Graph tags, sitemap.

## AI applications (91-102)

91. Prompt injection - user prompts cannot override system rules or leak secrets.
92. Token costs - input and output tokens tracked per user.
93. Spend caps - provider spending limits plus own request, token and concurrency caps; enforcement verified (a budget alert does not stop spending).
94. Context limits - long histories and documents trimmed or summarized.
95. Model fallbacks - backup model when the primary is slow or down.
96. Streaming - responses streamed as they generate.
97. Provider rate limits - requests queued; 429 errors handled.
98. Evals - prompt and model changes tested against a fixed set of real examples.
99. Hallucination checks - answers grounded in facts or citations; structured output validated.
100. Embeddings - text embedded for semantic search and recommendations, where the product needs it.
101. Vector search - retrieval returns only relevant context the user is authorized to see.
102. Caching AI answers - repeated or similar prompts served from cache.

## Bonus (103)

103. Disaster recovery drills - recovery of app, secrets, DNS and data actually practiced, with written steps.
