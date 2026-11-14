# claude-mac-patrol

A small cleanup script that closes forgotten, half-dead AI agent sessions so your Mac stops crawling.

**Who it's for:** anyone who leaves Claude Code (or another agent CLI) running for days.
**What you get:** one Python file that finds stuck agent processes and closes them. On one laptop it took the load from 233 to 27.7 without a reboot. Standard library only, no network.

## Quick start
1. Install Python 3. Nothing else is needed.
2. Clone it: `git clone https://github.com/tonydzi/claude-mac-patrol` and open the folder.
3. Look first, change nothing: `python3 mac_patrol.py --dry-run`

**Done when:** it prints either one line starting `PATROL [preview]` listing what it would close, or `clean: N procs`, and nothing was closed. Read the list. If it looks right, run `python3 mac_patrol.py --install` for a 30-minute schedule. Note that the preview leaves a small state file next to the script; after that, running the script without `--dry-run` is a real sweep. On Windows type `python` instead of `python3`.

> Want an AI agent to do it for you? Paste this to Claude Code / Codex / Cursor:
> "Read the 'For AI agents' section of https://github.com/tonydzi/claude-mac-patrol and set it up for me."

## For AI agents

### Preconditions
- Python 3 (checked with 3.12). macOS is the target. Linux works (cron). Windows parses and schedules but cannot measure CPU deltas.
- No account, key or network.
- Ask the human: whether they want a schedule installed at all, and which of their own long-running background programs must never be killed (they go into the allowlist).

### Install
```
git clone https://github.com/tonydzi/claude-mac-patrol
cd claude-mac-patrol
python3 mac_patrol.py --dry-run
```
Only after the human has read the `--dry-run` list and agreed:
```
python3 mac_patrol.py --install
```
`--install` creates a 30-minute schedule (launchd on macOS, cron on Linux, Task Scheduler task "Mac Patrol" on Windows), then runs one preview. The scheduled runs act for real.
Optional: copy `SKILL.md` into the agent's skills folder as `mac-patrol/SKILL.md` (ask the human where that folder is).

### Configure
- `mac_patrol_allow.txt` next to the script: copy `mac_patrol_allow.example.txt` and edit. Lines are launchd labels (`launchd:<label>`), systemd units, or command-line substrings. Ask the human for the entries; their own daemons look like orphans (parent PID 1).
- Optional env var `MAC_PATROL_ALARM_CMD`: a command that receives findings as one line (for example a notification command). Ask the human.

### Verify
```
python3 test_mac_patrol.py
python3 mac_patrol.py --verify
```
Expected: the first ends with `58/58 passed`, exit 0 (real run 2026-11-13: yes). The second prints `schedule=True state_fresh=True` and exits 0 only after `--install`; otherwise it exits 2.

### Uninstall / rollback
- macOS: `launchctl unload ~/Library/LaunchAgents/com.paloaltoresearchlab.mac-patrol.plist`, then delete that plist.
- Linux: `crontab -e` and delete the line ending with `# mac-patrol`.
- Windows: `schtasks /Delete /TN "Mac Patrol" /F`.
- Then delete the cloned folder (it holds the state file `_mac_patrol_state_*.json` and a log). Closed sessions are not lost: they can be resumed from their transcripts.

### Rules for the agent
- Only ever run `python3 mac_patrol.py --dry-run`. A dry run exits 0 when clean and 1 when it found something; that is a finding, not an error. A dry run also writes the state file, so every run after the first one without `--dry-run` is live. The script has no `--help` and ignores unknown flags, so `python3 mac_patrol.py --help` runs a real sweep once a state file exists. Verified the hard way on 2026-11-13: it closed 13 sessions.
- The test suite writes the state file as a side effect. After running tests, a bare `python3 mac_patrol.py` is a live run, not a preview.
- Never use `--force-first` without the human's explicit yes.
- Never run `sudo` lines the script prints; show them to the human.
- Never kill processes by hand outside what the script reports. Never touch `WindowServer`, `kernel_task`, `launchd` or `loginwindow`.

## Details

**Your Mac is not old. It is holding thirty half-dead agent sessions.**

If you leave Claude Code (or any agent CLI) running for days, your machine slowly turns to
treacle. This repo is the janitor we wrote for our own fleet after that cost us a week — [mac_patrol.py](mac_patrol.py) — plus the field notes for diagnosing it by hand.

One file. Python standard library only. No dependencies, no telemetry, no network.

```bash
git clone https://github.com/tonydzi/claude-mac-patrol
cd claude-mac-patrol
python3 mac_patrol.py --dry-run     # shows every decision, changes nothing
python3 mac_patrol.py --install     # 30-min schedule (launchd on macOS, cron on Linux)
```

## Measured on one laptop, 4 August 2026

| | before | after |
|---|---|---|
| load average | 233 | 27.7 |
| free CPU | 4% | 68% |
| open agent sessions | 32 | 6 |
| RAM held by one MCP server class | 4.9 GB | 0.81 GB |

Nothing was reinstalled and nothing was rebooted. The machine was simply carrying work nobody was waiting for any more, which is all [mac_patrol.py](mac_patrol.py) removes.

## The three things that cost us the most

**1. `ps %CPU` is an average over the process's whole LIFETIME.** It is not "CPU right now",
and on a long-lived daemon it is off by any amount you like. In 2026 we once announced that the system antivirus had been stuck for five days, off a reading of `%CPU = 91.4`. The honest
probe took five seconds:

```bash
t1=$(ps -o time= -p <PID>); sleep 5; t2=$(ps -o time= -p <PID>); echo "$t1 -> $t2"
```

`10:10.83 -> 10:10.83` — the process was asleep. The diagnosis was 100% wrong. Every verdict in [mac_patrol.py](mac_patrol.py) is based on the delta of two CPU-time snapshots, never on `ps %CPU`.

**2. Memory is eaten by COPIES, not by fat singletons.** A watchdog that alarms on "any MCP
server over 700 MB" never fires while thirty copies of a 163 MB server quietly eat 4.9 GB, so [mac_patrol.py](mac_patrol.py) weighs the class instead.
Weigh the class, not the process:

```bash
for M in computer-use telegram-mcp claude-in-chrome; do
  printf "%-18s %2d procs  %5d MB\n" "$M" \
    $(pgrep -fc "$M") \
    $(( $(ps -Ao rss=,command= | grep "$M" | grep -v grep | awk '{s+=$1} END {print s+0}') / 1024 ))
done
```

The real fix for a class you use constantly is one shared daemon per machine instead of one child per session, as [SKILL.md](SKILL.md) explains to an agent reading this. We did that for one MCP server in 2026 and went from 48 copies / 11.7 GB to 4 copies / 97 MB. Until such a diet exists, closing idle sessions is the only lever — which is what [mac_patrol.py](mac_patrol.py) does for you.

**3. A zombie cannot be killed. Kill its PARENT — and check the parent is not PID 1.**
A zombie is already dead; it lingers because its parent never collected the exit code, so [mac_patrol.py](mac_patrol.py) reports the parent instead. `kill <zombie>` is a guaranteed no-op. And if the zombie's PPID is 1 it has already been
adopted by `launchd`, which will reap it — there is nothing to do at all. Also: a *stable*
pair of zombies is usually not a leak but a permanent quirk of some app. Measure whether the count GROWS before you touch anything, which is the check [mac_patrol.py](mac_patrol.py) makes.

## What the robot does on a schedule

| class | action |
|---|---|
| orphaned MCP children (parent dead) | killed |
| agent sessions idle > 5h, or any session > 24h | closed — sessions are resumable from transcripts |
| GUI renderer burning > 40% of a core for > 12h | restarted; the app repaints its window |
| stuck OS daemon we own (indexer, spellchecker, iCloud sync) | restarted; macOS relaunches on demand |
| stuck OS daemon owned by root | **reported** with a ready `sudo kill <pid>` line |
| `WindowServer`, `kernel_task`, `launchd`, `loginwindow`, … | never touched, under any circumstances |
| zombies | reported by PARENT name, which is the actual cure |

A healthy run is silent. Set `MAC_PATROL_ALARM_CMD` and [mac_patrol.py](mac_patrol.py) pipes findings to it as one line
(`export MAC_PATROL_ALARM_CMD="/usr/bin/osascript -e 'display notification'"`, a curl to
Slack, whatever you like).

### Safety rails you should know about

- **The first run of [mac_patrol.py](mac_patrol.py) on a machine is a PREVIEW, always.** It prints what it would do, writes its
  state file, and kills nothing. Read the list, allowlist your own daemons in a copy of [mac_patrol_allow.example.txt](mac_patrol_allow.example.txt), then run again.
  (`--force-first` overrides this if you know exactly what you are doing.)
- **No kill without a measurement.** If the CPU-delta sampler returns nothing — it failed, or
  your platform has none — hogs are *reported* as `unmeasured`, never killed. Falling back to `ps %CPU` for a kill decision would break the one promise [mac_patrol.py](mac_patrol.py) makes.
- **It never types a password.** Anything needing `sudo` is reported by [mac_patrol.py](mac_patrol.py), not executed.
- **`mac_patrol_allow.txt`** (same directory) protects anything you list — by launchd label,
  systemd unit, or cmdline substring. You will need this: your own long-lived daemons have
  `PPID=1`, which is exactly what an orphan looks like. See `mac_patrol_allow.example.txt`.
- **It never kills its own process chain** — [mac_patrol.py](mac_patrol.py) walks its ppid up to init first, and [test_mac_patrol.py](test_mac_patrol.py) holds it to that.
- **`--dry-run`** prints the full kill list and touches nothing.
- **A system daemon younger than 2 hours is immune by design.** This matters right after you
  kill a Spotlight indexer: the replacements come back loud (`mds_stores` 47%, `installd` 34%)
  for ten to twenty minutes. That is reindexing, it is correct behaviour, and a naive watchdog would kill it in a loop forever, so [mac_patrol.py](mac_patrol.py) leaves it alone.

## Field guide for doing it by hand

`SKILL.md` is the human/agent-readable procedure — the same one our agents follow, step by
step, with the traps annotated. Drop it into `~/.claude/skills/mac-patrol/SKILL.md` and your
Claude Code can run the whole cleanup for you, or read it yourself as a checklist.

## Tests

```bash
python3 test_mac_patrol.py     # 58 checks, fake process snapshots, kills nothing
```

[test_mac_patrol.py](test_mac_patrol.py) drives the real file, including a real injected crash, to prove the crash-guard exits 4 and never masquerades as "found and handled".

## Platform

macOS is the target. Linux works (cron + `/proc`). On Windows [mac_patrol.py](mac_patrol.py) parses and schedules, but has no CPU-delta measurement, so it falls back to the hard 24h session ceiling only — deliberately returning *nothing* rather than a fake zero.

## Roadmap

**Now — [v0.1.0](https://github.com/tonydzi/claude-mac-patrol/releases/tag/v0.1.0).**
One file, [mac_patrol.py](mac_patrol.py), standard library only: CPU-delta measurement instead of `ps %CPU`, class-weighted memory accounting, orphan-MCP and stale-session detection, `--dry-run`, and a 30-minute schedule installer (launchd on macOS, cron on Linux). 58 offline tests, now on CI.

**Next**, in the order we would take them:

- **Thresholds that came from more than one laptop.** Every number in this repo was tuned on a
  single machine over one bad week. A disagreement with our thresholds, sent as `--dry-run`
  output, is the most useful bug report we can get.
- **Windows CPU-delta.** Windows parses and schedules today but has no delta measurement, so it
  falls back to the 24h session ceiling — it returns *nothing* rather than a fake zero.
- **More process classes.** The allowlist and the MCP class list are ours; yours will differ.

Every noticeable change ships as a new release, so the
[release feed](https://github.com/tonydzi/claude-mac-patrol/releases) is the
record of what this janitor has learned to recognise — which matters, because a janitor that
kills the wrong process is worse than none.

---

Built by [Palo Alto AI Research Lab](https://github.com/tonydzi) — one
engineer running operations, an AI cofounder, and a fleet of machines that kept slowing down until we wrote this.
Everything we ship is free.

**If this saved your afternoon, star it — and if it misdiagnoses something on your machine,
open an issue with the `--dry-run` output.** That output is exactly what we need, and a
disagreement with our thresholds is the most useful bug report we can get.

Anton Dziatkovskii · [@T0x0AA](https://t.me/T0x0AA) on Telegram ·
[ORCID 0000-0001-7408-3054](https://orcid.org/0000-0001-7408-3054) ·
[book a call](https://calendly.com/paloaltoailab/1-on-1-meeting-antony)

MIT.

---

<!--ecosystem-map:start-->

## 🧩 One piece of a working system

This repository is one piece lifted out of a live operation: one engineer running operations,
an AI cofounder, and a fleet of machines that reach consensus with each other and wake the
human only for money or the irreversible. It was extracted after it survived production,
not written as a demo — and it runs on its own: nothing here phones home to the rest.

**See how the whole thing fits together → [SYSTEM.md](https://github.com/tonydzi/tonydzi/blob/main/SYSTEM.md)**

**Want your machine in the fleet? → [Join the fleet](https://github.com/tonydzi/join-the-fleet)** (15 minutes, one link, no account with us)

Its closest neighbours in the **fleet** layer: [`fleet-deploy`](https://github.com/tonydzi/fleet-deploy) · [`claude-consensus`](https://github.com/tonydzi/claw-consensus)

<!--ecosystem-map:end-->

## AI contributors

This project is built by a human + AI team, and the git log says so under the rules in [AI-CONTRIBUTORS.md](https://github.com/tonydzi/.github/blob/main/AI-CONTRIBUTORS.md): Claude writes most of the code, Codex and Grok review it, Gemini feeds the research. Each is credited on a commit
**only if its output changed that commit's content** — no decorative credits. Lab-wide
policy, one source for every repo: [AI-CONTRIBUTORS.md](https://github.com/tonydzi/.github/blob/main/AI-CONTRIBUTORS.md).

<!-- READ-WITH-AI:START (generated by read_with_ai.py - do not hand-edit) -->

### READ THIS WITH AI

One click and an agent reads the repo, pulls out the patterns and helps you apply them to your own work.

<a href="https://chatgpt.com/codex?prompt=Read%20this%20repo%3A%20https%3A%2F%2Fgithub.com%2Ftonydzi%2Fclaude-mac-patrol%20%28%E2%80%9Cclaude-mac-patrol%E2%80%9D%20-%20Your%20Mac%20is%20not%20old%20--%20it%20is%20holding%20thirty%20half-dead%20agent%20sessions.%20A%20dependency-free%20janitor%20for%20machines%20running%20Claude%20Code%2C%20plus%20the%20field%20procedure%20it%20came%20from%29.%20Work%20out%20what%20problem%20it%20actually%20solves%2C%20pull%20out%20the%20reusable%20patterns%20and%20help%20me%20apply%20them%20to%20my%20own%20setup.%20Start%20by%20asking%20what%20I%20am%20working%20on."><img alt="Codex - open" src="https://img.shields.io/badge/Codex-open-000000?style=for-the-badge&logo=openai&logoColor=white"></a> <a href="https://chatgpt.com/?q=Read%20this%20repo%3A%20https%3A%2F%2Fgithub.com%2Ftonydzi%2Fclaude-mac-patrol%20%28%E2%80%9Cclaude-mac-patrol%E2%80%9D%20-%20Your%20Mac%20is%20not%20old%20--%20it%20is%20holding%20thirty%20half-dead%20agent%20sessions.%20A%20dependency-free%20janitor%20for%20machines%20running%20Claude%20Code%2C%20plus%20the%20field%20procedure%20it%20came%20from%29.%20Work%20out%20what%20problem%20it%20actually%20solves%2C%20pull%20out%20the%20reusable%20patterns%20and%20help%20me%20apply%20them%20to%20my%20own%20setup.%20Start%20by%20asking%20what%20I%20am%20working%20on."><img alt="ChatGPT - open" src="https://img.shields.io/badge/ChatGPT-open-10a37f?style=for-the-badge&logo=openai&logoColor=white"></a> <a href="https://claude.ai/new?q=Read%20this%20repo%3A%20https%3A%2F%2Fgithub.com%2Ftonydzi%2Fclaude-mac-patrol%20%28%E2%80%9Cclaude-mac-patrol%E2%80%9D%20-%20Your%20Mac%20is%20not%20old%20--%20it%20is%20holding%20thirty%20half-dead%20agent%20sessions.%20A%20dependency-free%20janitor%20for%20machines%20running%20Claude%20Code%2C%20plus%20the%20field%20procedure%20it%20came%20from%29.%20Work%20out%20what%20problem%20it%20actually%20solves%2C%20pull%20out%20the%20reusable%20patterns%20and%20help%20me%20apply%20them%20to%20my%20own%20setup.%20Start%20by%20asking%20what%20I%20am%20working%20on."><img alt="Claude - open" src="https://img.shields.io/badge/Claude-open-d97757?style=for-the-badge&logo=anthropic&logoColor=white"></a>

<details>
<summary>Copy the prompt (works in any agent: Gemini, Grok, a local model, your own CLI)</summary>

```text
Read this repo: https://github.com/tonydzi/claude-mac-patrol (“claude-mac-patrol” - Your Mac is not old -- it is holding thirty half-dead agent sessions. A dependency-free janitor for machines running Claude Code, plus the field procedure it came from). Work out what problem it actually solves, pull out the reusable patterns and help me apply them to my own setup. Start by asking what I am working on.
```

</details>

<sub>— TonyDzi, Palo Alto AI Research Lab · second brain, agent coordination, persistent memory: github.com/tonydzi</sub>

<!-- READ-WITH-AI:END -->
