# Security

Report security issues privately through GitHub's **Report a vulnerability** option if available, or contact the maintainer privately. Keep room codes, player tokens and request logs out of public issues.

## Hosting

- Serve the game over HTTPS. Keep authorization headers and request bodies out of logs.
- Leave `TRUST_PROXY` unset for direct connections. Set it to `1` only if a single trusted reverse proxy appends the client IP to `X-Forwarded-For` and direct access to the server is blocked.
- Disable response buffering for `/api/events`. Rooms live in memory on a single server.
