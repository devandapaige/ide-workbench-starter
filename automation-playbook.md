last updated: 2026-05-29

# Automation playbook (example)

Answer these five questions in plain language. This sample uses a fictional creator.

## 1. What automations do I currently run?

- Friday newsletter: scheduled send, 9:00 AM Eastern
- Event confirmation: registration form → immediate confirmation email
- Event reminders: 7 days before and 2 days before the live session

## 2. What does each one do if it fails?

- Newsletter fails: log into the platform and re-send manually by noon Eastern
- Confirmation fails: send a personal email from my inbox within 2 hours
- Reminder fails: post on social and send a one-line email before 10:00 AM Eastern

## 3. What is my client journey from first contact to follow-up?

- Signup → confirmation email → reminders → live session → replay link within 1 hour → one follow-up survey 48 hours later

## 4. What is my communication cadence?

See `my-rhythms.md`.

## 5. What does this context folder contain?

- `my-rhythms.md` — timing and policies
- `templates/` — reusable structures
- `.cursor/rules/my-workflow.mdc` — Cursor behavior
- `AGENTS.md` — project boundaries for AI tools
- `automation-playbook.md` — this document
