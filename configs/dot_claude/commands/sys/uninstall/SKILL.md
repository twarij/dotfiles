---
name: uninstall
description: Cleanly remove Windows software and its leftovers (files, registry, services, drivers, scheduled tasks, firewall rules, startup entries). Runs the official uninstaller first, verifies what each leftover belongs to before touching it, quarantines instead of hard-deleting, and verifies the result. Use when the user wants to uninstall, clean-uninstall, or remove leftovers of a program — including ones already uninstalled.
---

# /sys:uninstall

Remove a Windows program and everything it left behind — safely and reversibly.

## Usage

```
/sys:uninstall <app name> [<app name> ...]
```

Works for apps that are still installed and for leftovers of apps already uninstalled.

## Principles

- **Official uninstaller first.** Leftover cleanup comes after, not instead.
- **Search wide.** Derive search terms from everything related to the app — publisher, vendor, launcher, product names — and look everywhere Windows keeps program state: files, registry, autostart, services and drivers, scheduled tasks, firewall rules, file and URL associations, the default user profile. Add locations specific to how the app was installed or distributed.
- **Identify by content, not by name.** A name match is a lead, not proof. Inspect each finding before classifying it — similarly named items often belong to a different product.
- **Check dependents before removing shared components.** Runtimes, drivers, and helper services are removable only when no other installed software still uses them. Never touch `System32`/`WinSxS` or Microsoft-signed system components.
- **Reversible by default.** Move files to `~/.uninstall-quarantine/<date>-<app>/` and export registry keys, tasks, and other config before deleting, so everything can be put back. Create a restore point only before removing drivers or services — the quarantine can't undo those. Permanently delete only with explicit agreement (e.g. large reinstallable binaries).
- **Confirm before removing.** Show each finding with what it is, the evidence, and its size. The user approves; ambiguous items are asked about individually.
- **Continue past failures.** One failed item — a locked file, a broken uninstaller, a denied registry key — must not stop the rest. Record it, continue, and deal with failures at the end.
- **Minimize interruptions.** Batch all admin work into one elevation, and capture its output to a log file since the elevated window isn't visible.
- **Verify, don't assume.** Rescan after removal. Report what's gone, what's left and why, and how to restore.

## Workflow

1. Identify the app, related names, install state, and running processes
2. If an official uninstaller exists: stop the app's processes, run it, and check what it actually removed
3. Scan for leftovers
4. Classify each finding as **remove**, **ask**, or **keep**, with evidence
5. Confirm with the user
6. Stop any processes still running from the app's folders; create a restore point if drivers or services are being removed; quarantine/export, then remove
7. Rescan and report; offer to block reinstall or purge the quarantine later when relevant

## Gotchas

- Files loaded by Explorer stay locked until sign-out — schedule them via `HKCU\...\RunOnce`
- A non-zero uninstaller exit code means check what's left, not that nothing happened
- `HKCR` is a merged view — delete from whichever of `HKCU\Software\Classes` / `HKLM\Software\Classes` actually holds the key
- Windows skips a new restore point if one was made in the last 24 hours — report it rather than assume it was created
