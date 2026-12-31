# Security Policy

## Supported Versions

Security fixes are applied to the latest code on `main` and the latest release.

| Version | Supported |
| --- | --- |
| `0.4.x` / `main` | Yes |

## Scope

This security policy covers all components shipped in this repository:

- Python client library (`atlgames`, sync and async)
- Command-line tool (`atlg`, the `cli` extra) and profile cookie storage (`~/.config/atlg/config.ini`)
- Local stdio MCP server (`atlg-mcp`, the `mcp` extra)
- Optional FastAPI REST service (`atlgames.api`, the `api` extra) and `examples/api/`
- Crossword file exporters (`atlgames.formats`) and file-writing helpers (`atlgames.files`)

Vulnerabilities in The Atlantic's website or APIs, or in Amuse Labs' PuzzleMe
platform, are out of scope here — please report those directly to The Atlantic
or Amuse Labs.

## Reporting a Vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

Please report vulnerabilities privately using
[GitHub Private Vulnerability Reporting](https://github.com/lukwam/atlantic-games/security/advisories/new).
If private reporting is unavailable, email the maintainer at `lukwam@gmail.com`.

When reporting, please include:

- Affected component(s) and version or commit SHA
- Reproduction steps or proof of concept
- Potential impact and any suggested remediation

**Never include real `atljwt6` or `atljwt` cookies, user UUIDs, or private
saved-game data in a report.**

## Response Process

This is an unofficial, independently maintained project. You can expect an
acknowledgement within 5 days, after which we will work with you to verify the
issue, prepare a fix, and coordinate disclosure.
