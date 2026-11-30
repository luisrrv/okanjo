# Spec: reset-email limits and session lifetime (slice 3a)

- Status: Draft (2026-11-30)
- ADRs: 0022, 0023, 0025

## Goal
Bound the password-reset emails anyone can make the app send, per address and per day, and give
every session a 30-day life so old ones are deleted.

## Out of scope
- CSP, the privacy policy page, publishing the LINE channel (3b).
- Account deletion, `secret_key_base` rotation (3c).
- Confirming email addresses at sign-up.
- Signing out other devices.

## Data model
No migration. Two cache keys (Solid Cache in production, `:memory_store` in tests):
- `rate_limit`'s own counter for the per-address limit.
- `password_resets/sent/<YYYY-MM-DD in Asia/Tokyo>`: emails sent that day, written with
  `Rails.cache.increment(key, 1, expires_in: 2.days)`.

## Interfaces
**`PasswordsController#create`** (route unchanged: `POST /passwords`), checked in this order:
1. Per IP: the existing `rate_limit to: 10, within: 3.minutes`.
2. Per address: `rate_limit to: 3, within: 1.hour, name: "per-address",
   by: -> { User.normalize_value_for(:email_address, params[:email_address].to_s) }`, with the
   same `with:` as the per-IP limit. `name:` keeps the two counters apart.
3. Daily cap: if today's count is already at 100, redirect to `new_password_path` with
   `alert: t("rate_limited")`, before looking up the user.
4. Otherwise, as today: when the address has an account, increment today's count and
   `deliver_later`; either way, redirect with the usual `sent` notice.

Put the cap behind a small class method so the controller reads plainly, e.g.
`PasswordResetCap.reached?` and `PasswordResetCap.record!`, with the limit (100) and the key in
one place. Where it lives (`app/models/`) is an implementation detail; keep it plain Ruby.

**`Session`:**
- `LIFETIME = 30.days` replaces `API_TOKEN_TTL` (update its two callers in
  `Api::V1::BaseController`).
- `scope :expired, -> { where(created_at: ...LIFETIME.ago) }`.

**`Authentication#start_new_session_for`:** the cookie becomes
`cookies.signed[:session_id] = { value: session.id, httponly: true, same_site: :lax,
expires: Session::LIFETIME.from_now }` instead of `cookies.signed.permanent`.

**`PurgeExpiredSessionsJob`:** `Session.expired.delete_all`, logging the count, like
`PurgeStaleGroupsJob`. Scheduled in `config/recurring.yml` (production) daily at 4:30am
Asia/Tokyo, after the occasion purge.

## Edge cases
- **Blank or missing address:** the per-address key is `""`; blank requests share one bucket of
  3 an hour. Fine: they never send email.
- **Case and spaces:** `" A@x.jp"` and `"a@x.jp"` share a bucket (the model's `normalizes`).
- **Address with no account:** counts toward its per-address bucket, never toward the cap.
- **Cap reached:** everyone gets `rate_limited`, account or not; nothing reveals who has one.
- **Day boundary:** the cap resets at midnight JST (`Time.current.in_time_zone("Asia/Tokyo")`).
- **Existing sessions:** cookies already set as permanent stay in browsers, but their rows are
  deleted 30 days after `created_at`, which signs them out.
- **API tokens:** already expire after 30 days by signature; the purge only removes their rows.
- **Between purges:** a session can outlive 30 days by up to a day. Acceptable.
- **Password reset:** still destroys all of the user's sessions, unchanged.

## Copy
No new copy. Limited requests reuse `rate_limited`:

| Key | Japanese | English gloss |
|---|---|---|
| `rate_limited` | しばらくしてからもう一度お試しください | Please try again later |

## Steps
1. **Reset limits:** the per-address `rate_limit` and the daily cap in `PasswordsController`,
   with request specs.
2. **Session lifetime:** `Session::LIFETIME`, the `expired` scope, the 30-day cookie, and the
   API callers renamed, with specs.
3. **Purge:** `PurgeExpiredSessionsJob`, its recurring entry, and a job spec.
4. **Docs:** ARCHITECTURE (status table row for 3a, Phase 3 section, the session flow),
   README if its Status mentions phase 3, HANDOFF; this spec's status.

## Verification
- `spec/requests/passwords_spec.rb`:
  - the 4th request for the same address within an hour gets `rate_limited` and sends nothing
    (`have_enqueued_mail` count), also when the address differs only in case or spaces;
  - another address is unaffected;
  - with the cap set to 100 already sent, a request for an existing address and one for an
    unknown address both get `rate_limited`, and nothing is enqueued;
  - a sent email increments the count; an unknown address doesn't.
- `spec/models/session_spec.rb`: `expired` includes a session created 31 days ago and excludes
  one created 29 days ago (`travel_to`).
- Sign-in request spec: the `session_id` cookie has an expiry about 30 days out, not 20 years.
- `spec/jobs/purge_expired_sessions_job_spec.rb`: deletes only expired sessions.
- API specs still pass with `Session::LIFETIME`.
- `bundle exec rspec`, `bin/rubocop`, `bin/brakeman`.
- **In production after deploy:** `bin/rails runner` shows the recurring task registered
  (`SolidQueue::RecurringTask.find_by(key: "purge_expired_sessions")`); a fresh sign-in's cookie
  shows a 30-day expiry in the browser's dev tools; the next morning's logs show
  "Purged N expired sessions".

## Open questions
None.
