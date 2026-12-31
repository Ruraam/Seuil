# Seuil

An operational continuity engine that keeps unfinished work from becoming forgotten problems.

Seuil records an operation as a succession of verifiable states. It distinguishes what was planned, what was undertaken, what actually happened, what was verified, and what remains unknown, so an interrupted operation can be resumed without inventing its state of progress.

Written in [ZYQ](https://github.com/Ruraam/Zyq). Experimental, version 0.5.

## What it does

- Append-only journal with a SHA-256 hash chain and terminal marker
- Declared evidence separated from file proofs (`file_sha256`, streamed, constant memory)
- Expected proof digests declared before the action, never adopted from observation
- Proof drift detected on resume without rewriting history
- Atomic compare-and-replace publication: a stale writer gets `conflict`, never a silent overwrite
- Read-only resume briefing: recorded status and current observation shown separately

## Guarantees and limits

Guaranteed, within cooperating writers:

- A torn or truncated journal is detected (`recovery_required` or `invalid`), never silently accepted
- A completed operation means its proofs matched at the last completion check
- Publication never overwrites a newer state than the one the change was built from

Not guaranteed:

- `actor` is a declaration, not an authenticated identity
- Writers that ignore the lock are outside the guarantee
- `published_not_durable` (rename done, directory sync failed) is reported, not hidden, and has not been fault-injected yet
- A SHA-256 chain detects tampering; it is not a signature

## Status

Qualified by execution: 112 scenario lines, exit 0, plus a real operation driven by separate CLI processes. Public presentation ready; not yet proven as a trusted operational tool in degraded conditions.

The full development archive is kept in `ARCHIVE.md`. See `DEMO.md` for a reproducible walkthrough.
