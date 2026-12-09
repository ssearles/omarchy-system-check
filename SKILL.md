---
name: omarchy-system-check
description: >
  Install, verify and repair the ssearles.system-check Omarchy bar widget, and
  fix its false "pacman.log imbalance (aborted transaction)" warning. Use when
  the system-check bar icon reports health findings, when pacman reports
  "98 started vs 99 completed" or another bogus aborted-transaction warning,
  when auditing an Arch/Omarchy machine after an interrupted or partial update,
  or when setting the widget up on another machine. Covers the drop-in plugin
  install, the one-file health-check fix, what every check means, and how to
  verify without changing the system.
---

# Omarchy system-check: install, diagnose, repair

This bundle contains the `ssearles.system-check` bar widget together with the
local fix for its false aborted-transaction warning. The widget is a third-party
plugin (upstream `ssearles/system-check`); the fixed file is
`bin/omarchy-health-check`.

Everything the checks do is **read-only**. The widget never removes packages,
edits configs or runs the repair commands it prints. Review every suggestion
before running it, and never write to `/usr/share/omarchy/`.

## What the widget does

One bar icon with the combined state of the checks below. Clicking it shows the
exact commands for this machine with Copy / Run in terminal / Defer / Close.

| Check | Finds |
|---|---|
| 1 | A stale `/var/lib/pacman/db.lck` left by a killed transaction |
| 2 | Local DB entries with no `desc` file (interrupted write) |
| 3 | Unbalanced `transaction started` / `transaction completed` markers in `/var/log/pacman.log` |
| 4 | Unmerged `.pacnew` config files under `/etc` |
| 5 | Orphaned packages (`pacman -Qtdq`) |
| 6 | Dependency problems (`pacman -Dk`) |
| 7 | Failed systemd units |
| 8 | Initramfs generation failure in the last update log (`/tmp/omarchy-update.log`) |

Exit codes for `omarchy-health-check`: `0` clean, `1` issues found,
`3` skipped because pacman/omarchy-update is running.

## Install on a machine that does not have it

From the directory containing this bundle:

```bash
# Back up an existing copy first, if present.
if [[ -d ~/.config/omarchy/plugins/ssearles.system-check ]]; then
  mv ~/.config/omarchy/plugins/ssearles.system-check \
     ~/.config/omarchy/plugins/ssearles.system-check.bak.$(date +%s)
fi

# Drop the bundle's plugin into place.
cp -a ssearles.system-check ~/.config/omarchy/plugins/

# Let the shell discover it, then enable it (and place it on the bar).
omarchy-shell shell rescanPlugins
omarchy plugin list | grep system-check
omarchy plugin enable ssearles.system-check
```

If it is enabled but not visible on the bar, place it explicitly:

```bash
omarchy bar put ssearles.system-check --after omarchy.clock
```

## Apply only the fix to an existing install

```bash
cp ssearles.system-check/bin/omarchy-health-check \
   ~/.config/omarchy/plugins/ssearles.system-check/bin/omarchy-health-check
chmod +x ~/.config/omarchy/plugins/ssearles.system-check/bin/omarchy-health-check
```

## The false imbalance warning

Check 3 used to count transaction markers only in the last 4000 lines:

```bash
started=$(tail -4000 "$pacman_log" 2>/dev/null | grep -c "transaction started" || true)
completed=$(tail -4000 "$pacman_log" 2>/dev/null | grep -c "transaction completed" || true)
```

On a log longer than 4000 lines the window can cut a transaction in half,
keeping its `completed` line but dropping its `started` line, and the check then
reports a bogus `98 started vs 99 completed (aborted transaction)`.

The fix counts the whole log:

```bash
started=$(grep -c "transaction started" "$pacman_log" 2>/dev/null || true)
completed=$(grep -c "transaction completed" "$pacman_log" 2>/dev/null || true)
```

Confirm the fix is in place:

```bash
grep -n 'grep -c "transaction started"' \
  ~/.config/omarchy/plugins/ssearles.system-check/bin/omarchy-health-check
```

## Verify

```bash
~/.config/omarchy/plugins/ssearles.system-check/bin/omarchy-health-check --fix
```

- `System looks clean.` and exit 0 means all checks passed.
- `ISSUE: …` and exit 1 lists findings plus suggested repairs.
- `SKIP: pacman/omarchy-update is running` and exit 3 means a package
  transaction is in progress. Wait for it to finish and run the check again.
  Do not delete `db.lck` while pacman is running.

## Acting on findings safely

- **Orphans:** review each first (`pacman -Qi <pkg>`), then remove only the ones
  you do not want. Omarchy's own flow is `omarchy update orphan pkgs`.
- **Stale lock:** remove `/var/lib/pacman/db.lck` only after confirming no
  `pacman` process is running.
- **`.pacnew`:** merge with `sudo pacdiff`, one file at a time.
- **Missing `desc`:** reinstall the listed packages with
  `sudo pacman -S --noconfirm <pkgs>`.
- Remove nothing you installed on purpose; "orphaned" only means no package
  currently requires it.

## Note on updates

The fix is upstream: `bin/omarchy-health-check` counts markers over the whole
log, and `tests/run-tests.sh` guards it (a long balanced log must stay clean,
a long unbalanced one must still be caught). Anything at or after the commit
that added those tests needs nothing re-applied; only an older copy does. The
full plugin in this bundle is a known-good snapshot, so replacing the whole
plugin directory also works.
