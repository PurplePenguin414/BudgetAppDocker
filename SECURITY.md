# Security Policy

This is a small, self-hosted, single-user budget dashboard (Node.js, Express, SQLite). It holds personal financial data, so security reports are taken seriously.

## Supported Versions

There are no versioned releases. Only the latest commit on `main` is supported with security fixes. If you run an older copy, pull the latest `main` and rebuild before reporting an issue.

| Version                | Supported          |
| ---------------------- | ------------------ |
| Latest `main`          | :white_check_mark: |
| Anything older         | :x:                |

## Reporting a Vulnerability

**Please do not open a public issue for a security problem.**

Report it privately in one of these ways:

1. **GitHub private vulnerability reporting (preferred):** go to the **Security** tab of this repository and choose **Report a vulnerability**.
2. **Email:** purplepenguin414@gmail.com

Please include:

- A description of the issue and its impact
- Steps to reproduce, or a proof of concept
- The affected file, endpoint, or page, if you know it
- Your deployment details if relevant (Docker or bare Node, reverse proxy in front or not)

### What to expect

This is a personal project maintained by one person, so these are good-faith targets, not guarantees:

- **Acknowledgement:** within 7 days
- **Status updates:** at least every 14 days until the report is resolved
- **If accepted:** I'll work on a fix on `main`, tell you when it lands, and credit you in the commit or release notes if you want credit.
- **If declined:** I'll explain why, for example if the behavior is by design or only possible with an already-compromised host.

Please give me a reasonable window to fix the issue before disclosing it publicly. 90 days is a good default.

## Scope

In scope:

- Authentication or session bypass
- Access to budget data without logging in
- Injection (SQL, XSS, and similar) and CSRF
- Exposure of secrets such as the password hash, session secret, or widget API key
- Flaws in the Dockerfile or `docker-compose.yml` that weaken a default deployment

Out of scope:

- Problems that need prior access to the host, the `.env` file, or the `data/` directory
- Missing HTTPS or a weak password on a deployment you control (see below)
- Denial of service from unrestricted traffic with no reverse proxy in front
- Vulnerabilities in third-party dependencies with no demonstrated impact on this app. Please report those upstream.

## Hardening Your Own Deployment

This app is meant to be run privately by the person who owns the data. If you self-host it:

- **Use HTTPS.** Put it behind a reverse proxy (Apache, Nginx, Caddy) with a valid certificate. The default `docker-compose.yml` binds to `127.0.0.1` so the app is not exposed directly. Keep it that way.
- **Use a strong password.** Generate the hash with `node hash-password.js "yourpassword"` and put only the hash in `.env`.
- **Set a unique `SESSION_SECRET`.** Use a long random value, for example `openssl rand -hex 32`. Never keep the placeholder from `.env.example`.
- **Limit login attempts.** Add rate limiting or fail2ban-style protection at the reverse proxy for the login endpoint.
- **Protect the widget key.** If you use the mobile widget, set `WIDGET_API_KEY` to a random value (`openssl rand -hex 24`) and treat it like a password. Leave it empty to disable the widget endpoint.
- **Never commit secrets or data.** `.env` and `data/*.db` are in `.gitignore`. Keep them out of git, and don't post them in issues or screenshots.
- **Back up and restrict `data/`.** The SQLite database is your whole budget. Limit file permissions on it and back it up somewhere private.
- **Keep it updated.** Pull the latest `main` and rebuild (`docker compose up -d --build`) regularly.
