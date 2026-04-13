# Examples

Real-world usage scenarios for each skill.

---

## `/musk:debug` — Debugging a Silent Data Corruption

**Scenario:** An API endpoint returns correct data 95% of the time but occasionally returns stale results. No errors in logs.

**How the skill guides you:**

**Step 1 — Define failure:**
Claude asks for expected vs. observed behavior. You clarify: "GET /api/orders should return the latest order state, but ~5% of requests return data that's 30-60 seconds stale."

**Step 2 — Reproduce and minimize:**
Claude asks about conditions. You discover it only happens under concurrent writes. Claude helps you build a minimal test: two concurrent PUT requests followed by a GET.

**Step 3 — Trace data flow:**
Claude traces: request → route handler → cache check → database query → response. Identifies the cache layer as the divergence point.

**Step 4 — Broken assumptions:**
Claude identifies the assumption: "cache invalidation happens before the response is sent." Testing reveals the cache invalidation is async and sometimes completes after the next read.

**Step 5 — Root cause:**
Race condition between async cache invalidation and subsequent reads. The cache TTL masks it most of the time.

**Step 6 — Minimal fix:**
Make cache invalidation synchronous in the write path. 3-line change.

**Step 7 — Verify:**
Concurrent test passes. No regression in response times (invalidation adds <2ms).

---

## `/musk:simplify` — Reducing a Bloated Service

**Scenario:** A notification service has grown to 15 classes, 4 abstract interfaces, 2 factory patterns, and a plugin system. It sends emails and Slack messages.

**How the skill guides you:**

**Step 2 — Question requirements:**
Claude asks what each component does. You realize: the plugin system was added "in case we need SMS someday." The factory pattern exists because "we might switch email providers." Neither has happened in 2 years.

**Step 3 — Delete:**
Claude proposes removing: plugin system (no plugins exist), factory pattern (one implementation each), 2 abstract interfaces (single implementations), 3 utility classes (used once each). You approve.

**Step 4 — Simplify:**
Claude proposes merging the email sender and Slack sender into a single notification module with two methods. The 15-class hierarchy becomes 1 module with 2 functions and a shared config.

**Result:** 15 classes → 1 module. 4 interfaces → 0. Build time drops. New team members onboard in minutes instead of days.

---

## `/musk:design` — Designing a Rate Limiter

**Scenario:** You need to add rate limiting to your API. Temptation is to reach for a distributed rate limiting library with Redis.

**How the skill guides you:**

**Step 2 — Constraints:**
Claude asks about scale. You have 50 requests/second, single server, 200 users.

**Step 3 — Strip assumptions:**
Claude challenges: "Do you need distributed rate limiting?" At 50 rps on one server, no. "Do you need Redis?" No — in-memory is sufficient. "Do you need per-user granularity?" Yes, but a simple map suffices.

**Step 4 — Minimal architecture:**
An in-memory token bucket per user. One map, one middleware function. No external dependencies.

**Step 5 — Cost floor:**
Theoretical minimum: ~100 bytes per user in memory, <1ms per request check. No infrastructure cost.

**Result:** Instead of adding Redis + a rate limiting library + configuration + monitoring, you write 40 lines of code with zero dependencies. It handles your actual load with room to spare.

---

## `/musk:challenge` — Stress-Testing a Migration Plan

**Scenario:** Team plans to migrate from PostgreSQL to MongoDB because "we need flexible schemas for our new feature."

**How the skill guides you:**

**Step 2 — Extract assumptions:**
Claude extracts:
- "We need flexible schemas" — Is the schema actually changing frequently?
- "MongoDB handles this better" — Have you benchmarked your specific query patterns?
- "Migration will take 2 sprints" — Based on what estimate?
- "Downtime will be minimal" — What's the data migration strategy?

**Step 3 — Test each:**
- Schema changes: You've changed the schema 3 times in 18 months. Not frequent.
- Performance: Your queries are relational joins. MongoDB would require denormalization.
- Timeline: No one on the team has production MongoDB experience. 2 sprints is optimistic.
- Migration: 50GB of relational data with foreign keys. Non-trivial.

**Step 4 — Bottleneck:**
The actual problem is that one table needs 3 optional JSON fields. That's it.

**Step 5 — Alternatives:**
1. Add a JSONB column to the existing table. 1 migration, 0 infrastructure changes.
2. If you genuinely outgrow Postgres later, migrate with data and experience.
3. Test the JSONB approach in 1 day vs. committing to a 2-sprint migration with unknown unknowns.

**Result:** The team adds a JSONB column in an afternoon instead of migrating databases.

---

## `/musk:postmortem` — Analyzing a Failed Deployment

**Scenario:** Friday 5pm deploy took down the checkout flow for 2 hours.

**How the skill guides you:**

**Step 1 — Define failure:**
Claude pushes for precision. "Deploy broke checkout" becomes: "v3.2.1 deployed at 17:04 UTC caused 500 errors on POST /api/checkout. 100% failure rate. 1,847 users affected. Revenue impact: ~$12,000. Resolved at 19:11 UTC by rollback."

**Step 2 — Timeline:**
- 16:45 — PR merged after 1 approval (usually requires 2)
- 17:04 — Auto-deploy triggered
- 17:04 — Errors begin
- 17:31 — Alert fires (27-minute delay)
- 18:15 — On-call engineer starts investigating
- 18:52 — Root cause identified (missing DB migration)
- 19:11 — Rollback completed

**Step 3 — Root cause:**
The PR added a column reference in code but the migration wasn't included in the PR. The code queried a column that didn't exist.

**Step 4 — Contributing factors:**
- Single reviewer missed the missing migration
- 27-minute alert delay (threshold too high)
- 44-minute gap between alert and investigation (no on-call during deploy)
- No pre-deploy migration check in CI

**Step 5 — Lessons and actions:**

| Finding | Action | Validation |
|---------|--------|-----------|
| Missing migration | CI check: code references must have corresponding migrations | Test with a PR that references a new column without migration |
| Single reviewer | Enforce 2-reviewer minimum for DB-touching PRs | Branch protection rule |
| Alert delay | Lower error rate threshold from 10% to 1% | Trigger test alert |
| No deploy-time coverage | Add on-call requirement during deploy windows | Calendar integration |

---

## `/musk:cost` — Reducing Cloud Spend

**Scenario:** AWS bill jumped from $3,000/month to $8,000/month over 6 months. "We need to optimize."

**How the skill guides you:**

**Step 2 — Decompose:**
Claude breaks down the $8,000:
- EC2 instances: $4,200 (52%)
- RDS: $1,800 (23%)
- S3 + CloudFront: $900 (11%)
- Lambda: $600 (8%)
- Other: $500 (6%)

**Step 3 — Dominant term:**
EC2 at 52%. Everything else is noise until this is addressed.

**Step 4 — Theoretical minimum:**
Your actual CPU utilization averages 12%. You're running 6 instances when peak load needs 2. Theoretical minimum EC2 cost: ~$1,400/month.

**Step 5 — Waste sources:**
- Over-provisioned instances: running c5.2xlarge when c5.large handles peak ($2,100 waste)
- No auto-scaling: 6 instances 24/7 when you need 2 at night ($700 waste)
- Dev/staging instances running 24/7: used 8 hours/day ($400 waste, non-EC2)

**Step 6 — Recommendations:**

| Change | Savings | Effort | ROI |
|--------|---------|--------|-----|
| Right-size to c5.large | $2,100/mo | 2 hours | Extreme |
| Add auto-scaling (2-4 instances) | $700/mo | 4 hours | High |
| Schedule dev/staging shutdown | $400/mo | 1 hour | High |

**Result:** $3,200/month savings from 7 hours of work. Bill drops to $4,800. The remaining $1,800 gap to theoretical minimum comes from RDS over-provisioning — next iteration.
