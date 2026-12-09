# SubwaySync

**Personalized NYC subway service-change alerts, delivered straight to your calendar.**

🔗 **Live:** [www.subwaysync.com](https://www.subwaysync.com)
🔒 Source is private (SubwaySync is being developed as a product). Engineers evaluating my work can request read access.

<!-- TODO: add screenshots or a 60-second demo GIF: onboarding → dashboard → events showing up in a calendar app -->

---

## What it does

1. Sign up with email and password.
2. Pick the subway lines you ride and the weekly time windows you ride them (for example, *A/C/E, weekdays 7–9 am*).
3. Get a **private calendar link** and subscribe once from Apple Calendar, Google Calendar, Outlook, or any iCalendar client.
4. Every night SubwaySync pulls MTA planned work and updates your feed. Events show up only when they affect *your* lines during *your* windows.

## Architecture

```mermaid
flowchart LR
    MTA[MTA GTFS-realtime<br/>alerts feed] -->|daily 05:00 UTC| GHA[GitHub Actions<br/>nightly job]
    GHA -->|normalize + upsert<br/>newer revisions only| PG[(Supabase<br/>PostgreSQL)]
    GHA -->|rebuild per-user<br/>ICS feeds| ST[(Private<br/>storage bucket)]
    U[User] -->|sign up, choose<br/>lines + windows| APP[Flask app<br/>on Render]
    APP --> PG
    CAL[Any calendar app] -->|GET /feed/&lt;token&gt;.ics| APP
    APP -->|serve feed| ST
```

## Engineering highlights

**Ingestion pipeline**
- Pulls MTA's GTFS-realtime alerts, keeps planned-work entries, and normalizes route IDs and description text.
- **Idempotent upserts:** a service change is written only when the incoming revision is newer.
- Service changes that leave the feed are pruned.
- **Fails safe:** a bad fetch aborts the run instead of wiping stored data.

**Feed builder**
- Intersects each service change with each user's lines, then clips it to their weekly windows in `America/New_York`. It **stays correct across DST transitions**.
- Event IDs are stable and sequence numbers come from MTA revision times, so calendar apps **update events in place** instead of duplicating them.

**Security (least privilege, secure by default)**
- Sign-in rate limiting per IP **and** per email, and sign-up throttling.
- CSRF protection on every form, a strict Content-Security-Policy, HSTS, and `X-Frame-Options: DENY`.
- Secure, HttpOnly, SameSite session cookies with a short lifetime.
- Postgres **row-level security**, so the public API key can't read user data.
- Feed links are **256-bit random tokens**. Users can revoke them at any time, and account deletion cascades.
- Feeds are stored in a private bucket and served only through the app.

**Testing**
- 46 pytest tests covering DST edge cases, overlapping windows, event-ID stability, token-revocation races, partial-failure publishing, and account deletion.

## Key design decision: from Google Calendar OAuth to ICS feeds

The first version used Google OAuth to write events into a dedicated Google Calendar. I re-architected it around standard **iCalendar feeds**:

- **Easier signup:** no Google consent screen and no broad calendar-access permission.
- **Works with every calendar app,** not only Google Calendar.
- **Less sensitive data to hold:** no long-lived OAuth refresh tokens to store and protect.

## Stack

Python · Flask · Gunicorn · PostgreSQL (Supabase) · Supabase Auth & Storage · GitHub Actions · Render · pytest

## Data source

Service-change data comes from the MTA and is redistributed through SubwaySync's servers. The MTA does not guarantee that it is accurate, complete or timely.

---

*Built by [Alessandro Campigotto](https://github.com/algoradix).*
