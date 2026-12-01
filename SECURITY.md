# Security and privacy

This is a personal fork of [Navyansh Kothari's CAR OBD Dashboard AI](https://github.com/navyansh1/CAR-OBD-Dashboard-AI). Preserve upstream attribution and the MIT licence.

## Intended operation

- The dashboard is intended to run locally on the owner's Mac.
- The HTTP dashboard binds to `127.0.0.1` by default.
- No AI agent, autonomous agent, cloud inference service, telemetry upload or remote-control service is included in this fork.
- The diagnostic implementation is intended to be read-only. Manufacturer-specific requests are restricted to the read-only service allowlist in the code.

## Network exposure

The optional `--host` flag can bind the dashboard to a network interface other than loopback. That mode does not provide user authentication in this version.

- Keep the default loopback binding for normal use.
- Do not bind to `0.0.0.0` on public or untrusted networks.
- Do not expose the dashboard or its API through router port forwarding or a public tunnel.
- HTTPS encrypts transport but does not authenticate users.
- The dashboard API exposes vehicle state and trip telemetry; treat it as private information.

## Local secrets and data

- Never commit `.env`, API keys, certificates, private keys, local backups, or personal drive logs.
- Use the root `.gitignore` rules for local secrets and personal data.
- If a credential has ever been committed, revoke or rotate it at its issuing provider. Deleting the current file does not remove it from Git history.

## Reporting a security concern

Please do not publish secrets, vehicle identifiers, or private trip data in a public issue. Use GitHub's private vulnerability reporting feature if it is enabled for this repository; otherwise contact the maintainer privately through GitHub.
