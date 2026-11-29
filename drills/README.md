# Drills

Troubleshooting case studies, each documented as symptom → hypotheses → ruled out → root cause → fix → prevention → customer summary.

| Case | Topic | Key tools |
| ---- | ----- | --------- |
| [chmod 000 on a directory](chmod-000.md) | Permissions, path traversal | `chmod`, `namei` |
| [Ownership and access across users](ownership.md) | Ownership, SUID discovery | `chown`, `id` |
| [Runaway process triage](processes.md) | Process management, load | `ps`, `pgrep`, `kill` |
