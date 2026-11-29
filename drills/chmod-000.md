# chmod 000 on a directory — case study

## Symptom
`cat b/renamed.txt` returned "Permission denied" after `chmod 000 b`.
The file's own permissions were untouched (644).

## Hypotheses, in order of likelihood
1. Directory lost execute bit → can't traverse into it
2. File permissions changed too → `ls -la b`
3. Ran as wrong user → `whoami`, `id`

## What I ruled out, and how
- (2) ruled out: `ls -la b` showed renamed.txt still 644
- (3) ruled out: owner matched, no sudo involved

## Root cause
`chmod 000` stripped the execute bit from the directory itself.
Reading a file requires traverse (x) on every parent directory —
the file's own 644 was irrelevant.

## Fix
`chmod 700 b`

## Prevention
- Remember: directories need x to be entered, r to be listed
- Check the parent path, not just the file, on any permission error
- `namei -l <path>` shows perms on every path component

## Customer-facing summary
The folder itself had been locked down, so nothing inside it could
be opened even though the file was fine. Restored access in one
command. ~5 min.
