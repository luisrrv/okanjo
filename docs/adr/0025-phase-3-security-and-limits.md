# 0025. Phase 3: security and limits, and slice 3a (reset-email limits, session lifetime)

- Status: Accepted
- Date: 2026-11-30
- Decider: Luis

## Context
Phase 2 is live (0021–0024). Phase 3 was recorded on 2026-11-18 as a list of candidates
([ARCHITECTURE, Phase 3](../ARCHITECTURE.md)): a per-address limit on password-reset emails, a
Content Security Policy, a privacy policy page (so the LINE Login channel can be published),
purging expired sessions, and later account deletion and a `secret_key_base` rotation runbook.

What the code and production show today (2026-11-30):
- **Scale is tiny:** 2 users and 4 sessions.
- **Reset emails:** `PasswordsController#create` has only the generator's per-IP `rate_limit`
  (10 in 3 minutes). Oracle Email Delivery gives 3,000 emails a month free, then $0.085 per
  1,000 (0022), so money isn't the real risk. The real risks are flooding one person's inbox and
  getting the sending domain flagged, so Oracle suspends sending. Email addresses aren't
  confirmed (0022), so an attacker can sign up with other people's addresses and then request
  resets for them. A per-address limit alone doesn't bound the total.
- **Sessions:** the website's cookie is `permanent` (20 years); API tokens expire after 30 days
  (0023) but their rows stay. The `sessions` table doesn't record which kind a row is, and
  nothing deletes rows except sign-out and a password reset.

## Options considered
**Shape of the phase:**
1. **One ADR for the phase that also decides the first slice; later slices get their own
   rounds.** Pros: the overview and the first decisions in one place; later items are decided
   with what 3a teaches. Cons: later ADRs refer back here.
2. **Decide all six items now.** Cons: a long round; CSP and privacy decisions made before
   anything in the phase has shipped.
3. **One ADR per item, no phase ADR.** Cons: no single overview.

**Limiting reset emails:**
1. **Per address plus a daily cap.** `rate_limit` keyed by the normalized address, and a global
   cap on emails actually sent per day, both in the cache (Solid Cache). Pros: no migration, no
   gem; the cap bounds the total even with many addresses and many IPs. Cons: an attacker with a
   few registered addresses can use up the day's cap and block real resets until tomorrow.
2. **Per address only.** Cons: no bound on the total (registered addresses × the limit).
3. **A `users.password_reset_sent_at` column.** Pros: survives cache eviction. Cons: a
   migration, existing users only, and still no total cap.

**Session lifetime and purge:**
1. **30 days from sign-in for every session, purged daily.** The website cookie expires after
   30 days like an API token, and a recurring task deletes sessions created more than 30 days
   ago. Pros: no migration; one rule for both kinds. Cons: active website users sign in again
   every 30 days.
2. **30 days idle (sliding).** A `sessions.last_used_at`, touched at most daily. Pros: active
   users stay signed in. Cons: a migration and a write on reads.
3. **Purge expired API sessions only,** with a `kind` column. Cons: a migration; website
   sessions stay permanent and keep piling up.

**What a limited reset request shows:**
1. **The existing "try again later" message** (`rate_limited`), as the per-IP limit does today.
2. **The usual "email sent" notice,** silently. Cons: a real user who hits the cap waits for an
   email that never comes.

## Decision
- **Shape: option 1.** Phase 3 has three slices, each designed in its own round:
  - **3a (this ADR):** the reset-email limits and the session lifetime and purge.
  - **3b:** the CSP (website and LIFF page), the privacy policy page, then publishing the LINE
    Login channel.
  - **3c:** account deletion and the `secret_key_base` rotation runbook.
- **Reset emails: option 1.**
  - **Per address:** at most 3 requests an hour for the same normalized address, through
    `rate_limit ... by:`, next to the existing per-IP limit.
  - **Daily cap:** at most 100 reset emails sent a day in total (the free tier's average). It
    counts emails sent, not requests, so requests for addresses with no account can't use it
    up.
- **Sessions: option 1.** Every session lives 30 days from sign-in. The website cookie gets a
  30-day expiry instead of `permanent`, and a recurring Solid Queue task deletes sessions
  created more than 30 days ago, daily.
- **Limited requests: option 1,** the existing `rate_limited` message. Once the daily cap is
  reached, every reset request gets it, whether or not the address has an account, so the
  message never reveals who has one.

## Consequences
- **Real resets can be blocked for a day** by someone who registers a few addresses and requests
  resets for them. Acceptable at this scale; the budget alerts and the logs show it.
- **The counters live in the cache,** so a cache eviction or a deploy that clears the cache
  resets them. Solid Cache is in the database and survives deploys; eviction only happens under
  size pressure.
- **Website users sign in again every 30 days,** and sessions from before this change end 30
  days after they started. Signing out on one device still doesn't sign out the others.
- **`Session` gets one lifetime constant** used by both the cookie and API tokens.
- **No migration and no gem.**
- 3b and 3c start with their own design rounds and ADRs.
