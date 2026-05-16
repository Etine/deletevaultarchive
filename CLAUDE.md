# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository overview

Single-script utility for bulk-deleting archives from an AWS S3 Glacier vault. `delete-archive.py` reads archive IDs from `output.json` (the output of `aws glacier list-vaults`/`get-job-output` for an inventory-retrieval job), shells out to `aws glacier delete-archive` for each one, and appends each successfully deleted ID to `deletion_log.txt` so the run is resumable.

There is no build system, package manifest, test suite, or CI. The repository is just the script and its git history.

## Running

```bash
# Prereqs: AWS CLI installed and configured with credentials that can delete from the target vault.
# `output.json` must exist in the working directory and contain {"ArchiveList": [{"ArchiveId": "..."}, ...]}.
python3 delete-archive.py
```

To run a single test or partial run, trim `output.json` to the IDs you want to process. Re-running is safe — IDs already in `deletion_log.txt` are skipped.

## Conventions and known issues

- **Vault name and account ID are hardcoded** in the `aws glacier delete-archive` command string (`awsexamplevault`, `111122223333`). These are placeholder values from the AWS docs; edit the f-string at `delete-archive.py:33` before running against a real vault, or parameterize them via `argparse`/env vars if generalizing.
- **`os` is used but not imported.** `os.path.exists(log_file_path)` at line 16 will raise `NameError` on first run. Any change that actually runs the script needs `import os` (or switch to `pathlib`).
- **`shell=True` with an interpolated archive ID** is a shell-injection vector if `output.json` is ever untrusted. Prefer `subprocess.run([...], check=True)` with a list argv when touching that call.
- The resume log is parsed by exact prefix match on `"Deleted Archive ID: "` — keep that format if you change the log line, or migrate both the writer and reader together.
