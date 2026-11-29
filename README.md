# lab

# Linux & IT Support Lab

Hands-on Debian lab: fundamentals drills, deliberate breakage, and written
troubleshooting case studies. Every write-up documents symptom → hypotheses
→ what was ruled out → root cause → fix → prevention, plus a plain-language
customer summary.

## Why

Career transition into IT support (helpdesk / NOC / technical support).
Goal is documented, verified competence — not tutorial completion.

## Case studies

- [Directory lockout via chmod 000](drills/chmod-000.md) — execute bit, path traversal, `namei`
- [Ownership and access across users](drills/ownership.md) — `chown`, `id`, SUID discovery
- [Runaway process triage](drills/processes.md) — `ps`, `pgrep`, `kill`, load

## Skills in progress

- Debian: users, groups, permissions, ownership, processes, log reading
- Networking: subnetting, DNS, routing — next
- Git: SSH auth, commit hygiene, branching

## Environment

Debian 12 on WSL2. Dedicated VM and homelab host pending.

## Contact

LinkedIn: <https://www.linkedin.com/in/adam-franco-gibim-385481446/>
