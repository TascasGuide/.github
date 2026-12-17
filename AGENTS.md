# AGENTS.md — TascasGuide Organization Defaults

This file holds organization-wide defaults for AI coding agents working on any repository under
`https://github.com/TascasGuide`.

Always read the target repository's own `AGENTS.md` (and `CLAUDE.md`) first — repository-level
instructions take precedence and specify exact schemas, commands, and constraints.

- Main guide playbook: [`TascasGuide/tascasguide.github.io/AGENTS.md`](https://github.com/TascasGuide/tascasguide.github.io/blob/main/AGENTS.md)

## Organization-wide hard rules

1. **Zero hallucination on place data**: Never invent or guess a house, open status, address,
   phone number, coordinate, price range, closing day, payment flag, or Google rating from model
   memory. Every fact must come from verified sources opened in the current session or explicit
   first-hand contributor input. Omit optional fields you cannot verify and flag the gap in the PR.
2. **Editorial bar**: Affordable, traditional, local places only (two price tiers: up to 12 € and
   12–25 € per person without wine). No fine dining, chains, hotel restaurants, or tourist traps.
3. **Language**: User-facing copy and place descriptions must be plain, concise **European
   Portuguese (`pt-PT`)**. Code, tests, and PR descriptions can be English.
4. **Security**: Never commit private credentials, `DATABASE_URL`, or secret API keys.
5. **Verification**: Run the repository's lint, typecheck, test, and build checks locally and
   report the exact commands and verification sources in the PR description.
