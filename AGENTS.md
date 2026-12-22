# AGENTS.md

## Project context
- This repository contains `script.sh`, a Bash script that gathers basic Linux system information (recon).
- Context: school project / testing.

## Coding rules
- Write readable Bash (`#!/bin/bash`) with clear sections and comments.
- Keep compatibility with older Linux targets (e.g., Metasploitable 2); do not add required dependencies.
- Preserve existing behavior and output style unless a change is requested.
- Prefer small, safe, and easy-to-understand changes.
- Keep new/updated user-facing text and comments in English (be consistent when editing existing Swedish text).
- Run `shellcheck script.sh` and fix reported issues where practical.

## Security checks
- **Read-only:** the script must not modify the system (no file writes, no config changes, no package installs).
- **No exfiltration:** no outbound network connections and no sending of collected data.
- **No secrets:** do not collect or print secrets (passwords, tokens, private keys, hashes, or sensitive credentials).
- **Safe code:** avoid dangerous patterns such as `eval` on untrusted input, downloading/executing remote code, or unsafe temporary files.
- **Review before commit:** run `shellcheck script.sh` and manually verify the script remains non-destructive and only reports system information.
