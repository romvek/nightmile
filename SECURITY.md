# Security policy

Nightmile is a self-hosted application that handles personal training data and, in later releases, health data such as sleep and heart rate. It also stores credentials for third-party services. I take security reports seriously.

## Supported versions

Nightmile has no stable release yet. Until v0.1.0 is tagged, only the latest commit on `main` is supported. After that, I will list supported versions here.

## Reporting a vulnerability

Please **do not open a public issue** for a security problem.

Use GitHub's private vulnerability reporting instead: open the repository's **Security** tab and choose **Report a vulnerability**. This sends the report to me privately.

A useful report includes:
- What the problem is and where it is (file, endpoint, or feature)
- Steps to reproduce it
- What an attacker could do with it
- The version or commit you tested

Please remove personal data from anything you attach. Do not include real tokens, API keys, activity files, or GPS tracks in a report or any public issue.

## What to expect

This is a personal project maintained by one person. I aim to acknowledge reports within about a week and will keep you updated on the fix, but I cannot promise a fixed timeline. If you would like credit once a fix is released, tell me in your report.

## Scope

Examples of issues I want to hear about:
- Authentication or session bypass
- Exposure of credentials, tokens, or personal data
- Injection, cross-site scripting, or request forgery
- Unsafe handling of webhook requests
- Secrets or personal data committed to this repository

Out of scope:
- Problems in Strava, Garmin, or other third-party services. Please report those to the provider.
- Issues that depend on an insecure deployment, such as exposing the app to the internet without HTTPS or with a default secret key
- Findings that need physical access to the server

## Guidance for people self-hosting Nightmile

- Keep the web interface on your local network or behind a tunnel or VPN. Do not expose it publicly without HTTPS and a strong login.
- Set a unique `DJANGO_SECRET_KEY` and database password. Never use the example values.
- Keep your `.env` file out of version control and restrict its file permissions.
- Treat your Garmin API key like a password. Rotate it before it expires, and revoke it if you think it leaked.
- If you enable Strava webhooks, expose only the webhook path, not the whole application.
- Back up your database and protect the backups, since they contain personal data.
