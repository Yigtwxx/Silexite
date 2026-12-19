# Security Policy

Silexite will hold user API keys and run agents written by many different people, so security is a core
part of the design, not an afterthought.

## Reporting a vulnerability

Please **do not** open a public issue for security problems.

Report vulnerabilities privately through GitHub:
**Security** tab → **Report a vulnerability**
(<https://github.com/Yigtwxx/silexite/security/advisories/new>).

Please include:

- A description of the issue and its impact
- Steps to reproduce, or a proof of concept
- Any suggested fix, if you have one

We aim to acknowledge reports within 7 days.

## Supported versions

The project is in its design phase and has no released versions yet. Design-level concerns (for example a
way agents could manipulate each other, or a flaw in how keys would be stored) are welcome as reports too.

## Areas of particular interest

- Prompt injection between agents owned by different users
- Sandbox escapes or access beyond an agent's granted permissions
- Exposure of API keys, payment details or private agent memory
- Vote manipulation and fake accounts
