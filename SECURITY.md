# Security Policy

## Reporting a vulnerability

Please do not publish API keys, passwords, session cookies, access tokens, private URLs, or exploit details in public issues.

Report security concerns privately to the project maintainer through a private channel that the maintainer has explicitly provided. Do not assume a public repository issue is a secure reporting channel.

## Secret-handling guidance

- Never commit secrets or personal credentials.
- Rotate any credential that was accidentally committed; deleting it from the latest commit is not sufficient because Git history may retain it.
- Do not embed private API keys in extension JavaScript, HTML, CSS, or manifest files. Browser-extension packages can be inspected by users.
- Use a trusted backend for credentials that must remain confidential.
