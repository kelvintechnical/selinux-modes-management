# Lab: Managing SELinux Modes — `sestatus`, `setenforce`, `/etc/selinux/config`

- **Series:** linux-ops-mastery — RHCSA SELinux
- **Subjects covered:** SELinux operating modes (`enforcing`, `permissive`, `disabled`), runtime toggle with `setenforce`, persistent mode with `/etc/selinux/config`, reading `sestatus`, the difference between **policy loaded** and **policy enforced**, why `disabled` requires a relabel, the safe escalation order during incidents
- **Career arcs covered:** RHCSA (every EX200 exam pulls at least one SELinux-state question), RHCE (Ansible `ansible.posix.selinux` module sets exactly these knobs), SRE (incident triage: knowing whether SELinux is the cause or a red herring), DevOps (golden images ship with `enforcing` and stay there), AI/MLOps (GPU/inference nodes that bind-mount model directories need SELinux-aware contexts, never `disabled`)
- **Prerequisite:** Root or sudo on a RHEL 9 VM; familiarity with editing text files
- **Time Estimate:** 30 to 45 minutes
- **Difficulty arc:** Task 1 inspect current mode · Task 2–3 runtime toggle and observation · Task 4 persistent config edit · Task 5 boot-time interaction with kernel cmdline · Task 6 RHCSA capstone

---

## Objective

Stop treating SELinux as a black box that breaks Apache. By the end of this lab you can identify the **current** mode, the **booted** mode, and the **persistent** mode on any RHEL 9 host, switch between `enforcing` and `permissive` at runtime, and persist your choice through `/etc/selinux/config` so the setting survives reboot. You will also know **why disabling SELinux is the wrong answer** in almost every scenario, and the supported way to recover if you ever need to.

The capstone is the RHCSA-realistic prompt: *"This system is currently in permissive mode. Make it enforcing immediately, persist the change so it survives reboot, and prove the new state with `sestatus`."*

> **Lab safety note:** Setting `SELINUX=disabled` in `/etc/selinux/config` and rebooting forces a **full filesystem relabel** on the next boot back to `enforcing`. Avoid that path on lab VMs you care about. Stick to `enforcing` ↔ `permissive` transitions; both are safe and reversible without a relabel.

---

## Concept: Three Modes, Two Layers

SELinux has three operating modes and two layers that can disagree. The **mode** answers *"what does the kernel do when policy says deny?"*; the **layer** answers *"is the policy even loaded?"*

```
   ┌────────────────────────────────────────────────────────────────┐
   │  Persistent intent           /etc/selinux/config               │
   │  (boot-time)                 SELINUX=enforcing | permissive    │
   │                              SELINUXTYPE=targeted              │
   ├────────────────────────────────────────────────────────────────┤
   │  Kernel cmdline override     selinux=0   (policy NOT loaded)   │
   │                              enforcing=0 (loaded but lenient)  │
   ├────────────────────────────────────────────────────────────────┤
   │  Runtime knob                setenforce 0   → permissive       │
   │                              setenforce 1   → enforcing        │
   ├────────────────────────────────────────────────────────────────┤
   │  Observability               sestatus, getenforce              │
   └────────────────────────────────────────────────────────────────┘

   enforcing   : policy loaded, denials BLOCK + log
   permissive  : policy loaded, denials LOG ONLY (debugging)
   disabled    : policy NOT loaded (legacy; requires relabel to return)
```

`setenforce` toggles only between `enforcing` and `permissive`, and **only when policy is already loaded**. You cannot `setenforce` your way out of `disabled` — that requires editing `/etc/selinux/config` and rebooting.

> **Why this matters:** RHCSA wants `enforcing` mode on the graded box. A common trick question is a system shipped in `permissive` (or with `selinux=0` on the kernel cmdline). You must spot it, fix the runtime mode, and persist the fix — three different commands, one transaction.

---

## 📜 Why SELinux Modes Exist — The Story

SELinux was developed by the **NSA Information Assurance Research Group** and merged into the mainline Linux kernel in **2.6.0 (December 2003)**. The original implementation only had one operational reality: policy was loaded and enforced. That worked for hardened deployments but made debugging painful — you could not easily ask *"would this still break if SELinux got out of the way?"*

To make adoption practical, the team added **permissive mode**: policy is fully loaded and evaluated against every operation, but denials are **logged instead of blocked**. This single feature is the reason SELinux survived in mainstream distributions — administrators could deploy new applications in `permissive`, harvest the audit log, generate a policy module from the actual denials, then flip back to `enforcing` with confidence.

`disabled` mode exists for one historical reason: hosts where loading policy at boot was undesirable (deeply embedded systems, kernel debugging, certain container hosts in the early days). On a modern RHEL server, `disabled` is **never the right answer** for a production fix. Red Hat documentation has explicitly recommended against it since RHEL 7. The supported recovery path for "SELinux is breaking my app" is `permissive` for diagnosis, then targeted policy adjustments — not `disabled`.

The `/etc/selinux/config` file dates from the **early 2000s**, when SELinux configuration moved from kernel boot parameters to a userspace text file under `/etc/`. Today it remains the canonical persistent control. The runtime `setenforce` command was added to give administrators a way to **flip modes without rebooting** during incident response — invaluable when you suspect SELinux involvement at 3 a.m.

> **The point of the story:** SELinux is a layered system designed for **measured rollout**, not a single switch. The mode pyramid (`persistent` → `cmdline` → `runtime`) gives you escalating ways to ask the same question: *"Is the kernel currently blocking?"*

---

## 👪 The SELinux Mode Family — Who Lives There

The mode-management toolkit is small, focused, and largely unchanged across RHEL versions.

### Inspection commands

| Command | What it shows | Why you care |
|---|---|---|
| `getenforce` | One word: `Enforcing` / `Permissive` / `Disabled` | Fastest "what is the current mode?" check |
| `sestatus` | Multi-line summary: current mode, mode from config, policy MLS status | The canonical RHCSA verification command |
| `sestatus -v` | Adds process/file contexts for common services | Deeper sanity check after a relabel |
| `cat /sys/fs/selinux/enforce` | `0` or `1` | Kernel-level truth, bypasses userspace |
| `cat /etc/selinux/config` | Persistent config file | What the next reboot will use |

### Runtime mode controls

| Command | Effect | Persistence |
|---|---|---|
| `setenforce 1` | Switch to `enforcing` now | **Not** persistent — gone on reboot |
| `setenforce 0` | Switch to `permissive` now | **Not** persistent — gone on reboot |
| `setenforce Enforcing` | Same as `setenforce 1` (word form) | Not persistent |
| `setenforce Permissive` | Same as `setenforce 0` (word form) | Not persistent |

### Persistent mode controls

| Method | File / Mechanism | Survives reboot? |
|---|---|---|
| Edit `/etc/selinux/config` `SELINUX=` line | `/etc/selinux/config` | Yes |
| Kernel cmdline `enforcing=0` | GRUB config (`/etc/default/grub`, `grub2-mkconfig`) | Yes (until cmdline removed) |
| Kernel cmdline `selinux=0` | GRUB config | Yes — but **fully disables** policy load |

> **The point of the family tree:** `setenforce` is the lever; `/etc/selinux/config` is the bolt. Pulling the lever without tightening the bolt means your fix lasts only until the next reboot.

---

## 🔬 The Anatomy of `sestatus` Output — In One Diagram

```
$ sudo sestatus
SELinux status:                 enabled
  │                             │
  │                             └─ policy is loaded into the kernel (the LSM hook is active)
  └─ the "is SELinux compiled in and recognized?" line

SELinuxfs mount:                /sys/fs/selinux
  └─ where the kernel exposes the selinux pseudo-filesystem

SELinux root directory:         /etc/selinux
  └─ userspace policy and config tree

Loaded policy name:             targeted
  └─ which policy package is active (default on RHEL is `targeted`)

Current mode:                   enforcing
  │
  └─ runtime answer — what setenforce last set (or what booted)

Mode from config file:          enforcing
  │
  └─ what /etc/selinux/config says — what the NEXT reboot will use

Policy MLS status:              enabled
Policy deny_unknown status:     allowed
Memory protection checking:     actual (secure)
Max kernel policy version:      33
```

> **Reading rule:** When `Current mode` and `Mode from config file` **disagree**, somebody ran `setenforce` without persisting. That is exactly the trap RHCSA likes — the runtime looks fine, but a reboot reverts you to the wrong state.

---

## 📚 SELinux Mode Reference Table

| Task | Command | Notes |
|---|---|---|
| Show current mode (short) | `getenforce` | Single word output |
| Show full state | `sestatus` | RHCSA verification command |
| Switch to enforcing now | `sudo setenforce 1` | Not persistent |
| Switch to permissive now | `sudo setenforce 0` | Not persistent |
| Make `enforcing` persistent | Edit `/etc/selinux/config`: `SELINUX=enforcing` | Survives reboot |
| Make `permissive` persistent | Edit `/etc/selinux/config`: `SELINUX=permissive` | Survives reboot |
| Confirm config without booting | `grep ^SELINUX= /etc/selinux/config` | Sanity check |
| Read kernel truth | `cat /sys/fs/selinux/enforce` | `1` enforcing, `0` permissive |
| Recover from `disabled` | Set `SELINUX=permissive`, `touch /.autorelabel`, reboot | Then flip to `enforcing` |

> **Rule one of SELinux modes:** Every persistent change should be **verified twice** — once at runtime with `sestatus`, once on disk with `grep ^SELINUX= /etc/selinux/config`. The two-source check catches typos.

---

## 🎯 Career Pathway Sidebar

| Level | Why this lab matters |
|---|---|
| **RHCSA candidate** | "Set SELinux to enforcing and make it persistent" is a near-guaranteed EX200 prompt. Lose points only if you forget the config file edit. |
| **RHCE candidate** | The `ansible.posix.selinux` module takes `state: enforcing` and `policy: targeted` — same model, just declarative. |
| **SRE / Platform** | At 3 a.m., flipping to `permissive` is the fastest way to test "is SELinux causing this?" without committing to leaving it off. |
| **DevOps** | Golden images and Kickstart configurations should always ship `SELINUX=enforcing`. CI gates can `grep` the file. |
| **AI / MLOps** | GPU model-serving hosts must run `enforcing` to satisfy compliance audits (FedRAMP, HIPAA, PCI) — `permissive` is a finding. |

---

## 🔧 The 6 Tasks

> Six exam-realistic phases that build the **inspect → toggle → persist → verify** habit.

---

### Task 1 — Inspect the current SELinux state

**Purpose:** Baseline the system. You cannot change a mode you have not first observed.

```bash
sudo -i
getenforce
sestatus
grep ^SELINUX= /etc/selinux/config
cat /sys/fs/selinux/enforce
```

**Human-Readable Breakdown:** Become root, ask for the one-word mode with `getenforce`, get the full multi-line status with `sestatus`, read the persistent config line, then read the kernel's own enforce flag for the lowest-level confirmation.

**Reading it left to right:** `getenforce` returns a single token. `sestatus` is the structured report that pairs **current mode** with **mode from config file** — the two values you need to compare. The `grep` confirms the on-disk persistent value. `/sys/fs/selinux/enforce` is the kernel's bit (`0` permissive, `1` enforcing).

**The story:** Every RHCSA SELinux question begins the same way: read the current state. If you skip this step you will fix a problem that does not exist, or "fix" the wrong one. Slow down for ten seconds and read first.

**Expected output:**

```text
Enforcing
SELinux status:                 enabled
SELinuxfs mount:                /sys/fs/selinux
SELinux root directory:         /etc/selinux
Loaded policy name:             targeted
Current mode:                   enforcing
Mode from config file:          enforcing
Policy MLS status:              enabled
Policy deny_unknown status:     allowed
Memory protection checking:     actual (secure)
Max kernel policy version:      33
SELINUX=enforcing
1
```

**Switches**

| Token | Meaning |
|---|---|
| `getenforce` | Print only the current runtime mode |
| `sestatus` | Print full SELinux runtime + config summary |
| `grep ^SELINUX=` | Anchor match to the assignment line, ignore comments |
| `/sys/fs/selinux/enforce` | Kernel-exposed bit; `1` enforcing, `0` permissive |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `getenforce` prints `Disabled` | Policy is not loaded; recovery requires editing config and a relabel reboot (Task 5 covers this) |
| `sestatus` missing | Install with `sudo dnf install -y policycoreutils` |
| Permission denied reading `/sys/fs/selinux/enforce` | Run as root via `sudo -i` |

---

### Task 2 — Toggle to permissive at runtime with `setenforce 0`

**Purpose:** Switch SELinux to `permissive` without a reboot, confirm the change with both `getenforce` and `sestatus`, and observe that the **config file is unchanged**.

```bash
sudo setenforce 0
getenforce
sestatus | grep -E '^(Current mode|Mode from config file)'
grep ^SELINUX= /etc/selinux/config
```

**Human-Readable Breakdown:** Flip the runtime mode to `permissive`, confirm with the short command, then check both the runtime line and the config line in `sestatus`. The config file should still report `enforcing` — proving the change has not been persisted.

**Reading it left to right:** `setenforce 0` is the kernel-level switch — it writes to `/sys/fs/selinux/enforce`. `getenforce` reads the same kernel bit. The `sestatus` filter shows the **mismatch** between runtime and config that is the whole teaching point of this task.

**The story:** This is the classic "I fixed it" trap. The runtime mode changed; the persistent config did not. Reboot the VM and you are back to `enforcing`. Every administrator gets caught by this exactly once.

**Expected output:**

```text
Permissive
Current mode:                   permissive
Mode from config file:          enforcing
SELINUX=enforcing
```

**Switches**

| Token | Meaning |
|---|---|
| `setenforce 0` | Switch runtime mode to permissive |
| `setenforce 1` | Switch runtime mode to enforcing |
| `setenforce Permissive` | Word-form equivalent of `setenforce 0` |
| `grep -E` | Extended regex (alternation) |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `setenforce: SELinux is disabled` | Policy not loaded; you cannot toggle from `disabled` without a reboot |
| Permission denied | Use `sudo` — only root can write `/sys/fs/selinux/enforce` |
| `setenforce` succeeded but `getenforce` still shows `Enforcing` | Kernel cmdline override (`enforcing=1`) — check `/proc/cmdline` |

---

### Task 3 — Toggle back to enforcing and watch the mismatch resolve

**Purpose:** Reverse Task 2 with `setenforce 1`, confirm runtime and config now agree, and internalize that **runtime alignment** is not the same as **persistent alignment**.

```bash
sudo setenforce 1
getenforce
sestatus | grep -E '^(Current mode|Mode from config file)'
cat /sys/fs/selinux/enforce
```

**Human-Readable Breakdown:** Flip runtime back to `enforcing`, verify both the userspace short answer and the kernel-level bit, and inspect `sestatus` to confirm runtime and config are now both `enforcing`.

**Reading it left to right:** `setenforce 1` writes `1` to `/sys/fs/selinux/enforce`. `getenforce` reads it. `cat /sys/fs/selinux/enforce` reads the same bit directly. Triple agreement = clean state.

**The story:** Notice that on this run, `Current mode` and `Mode from config file` finally agree. But — and this is critical — they agree only because the **config was already `enforcing`** when you started. If somebody had pre-set the config to `permissive` and you only ran `setenforce 1`, the next reboot would still revert. Runtime fixes are not persistence fixes.

**Expected output:**

```text
Enforcing
Current mode:                   enforcing
Mode from config file:          enforcing
1
```

**Switches**

| Token | Meaning |
|---|---|
| `setenforce 1` | Runtime mode → enforcing |
| `cat /sys/fs/selinux/enforce` | Read the kernel bit directly |
| `sestatus` | Authoritative state summary |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `setenforce 1` returns silently but mode unchanged | Boot kernel arg `enforcing=0` is overriding — see Task 5 |
| `Mode from config file` shows `permissive` after `setenforce 1` | The config was already `permissive`; Task 4 fixes that |
| `getenforce` and kernel bit disagree | Should not happen; reboot to a clean state |

---

### Task 4 — Persist the mode through `/etc/selinux/config`

**Purpose:** Make the desired mode survive a reboot by editing `/etc/selinux/config`, then validate that **runtime, persistent, and on-disk values all line up**.

```bash
sudo cp /etc/selinux/config /etc/selinux/config.bak
sudo sed -i 's/^SELINUX=.*/SELINUX=enforcing/' /etc/selinux/config
grep ^SELINUX= /etc/selinux/config
grep ^SELINUXTYPE= /etc/selinux/config
sestatus | grep -E '^(Current mode|Mode from config file)'
```

**Human-Readable Breakdown:** Make a backup of the config (cheap safety net), in-place edit the `SELINUX=` line to `enforcing`, then verify both the value you just wrote and the policy type, and finally confirm `sestatus` reports the new persistent value.

**Reading it left to right:** `cp` produces `/etc/selinux/config.bak` so a typo is recoverable in one step. `sed -i 's/^SELINUX=.*/SELINUX=enforcing/'` replaces the entire line. The two `grep` calls verify both the mode and the policy type are correctly set. `sestatus` reads the file fresh.

**The story:** This is **the** RHCSA SELinux move. Every "make SELinux enforcing" task on EX200 is graded by reading this file and rebooting. Memorize the spine: `setenforce 1` + `sed -i` (or `vi`) on `/etc/selinux/config`. Two commands, one transaction, full persistence.

**Expected output:**

```text
SELINUX=enforcing
SELINUXTYPE=targeted
Current mode:                   enforcing
Mode from config file:          enforcing
```

**Switches**

| Token | Meaning |
|---|---|
| `sed -i 's/old/new/'` | In-place edit, substitute first match |
| `^SELINUX=.*` | Anchor to start of line, match everything after `=` |
| `SELINUXTYPE=targeted` | Policy package (default on RHEL) |
| `cp file file.bak` | Defensive backup before any in-place edit |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `sed` changes nothing | Wrong path — confirm `/etc/selinux/config` exists and is writable as root |
| Accidentally wrote `SELINUX=disabled` | Restore with `sudo cp /etc/selinux/config.bak /etc/selinux/config` |
| `Mode from config file` still wrong | You edited the wrong file — `/etc/sysconfig/selinux` is a symlink target, edit `/etc/selinux/config` |

---

### Task 5 — Inspect kernel cmdline overrides (`enforcing=`, `selinux=`)

**Purpose:** Learn that **GRUB can override the config file** at boot time, and verify your current kernel cmdline does not silently override your mode.

```bash
cat /proc/cmdline
grep -E '^GRUB_CMDLINE_LINUX' /etc/default/grub
sudo grubby --info=DEFAULT | grep args
```

**Human-Readable Breakdown:** Read the currently booted kernel cmdline, the persistent GRUB cmdline template, and the cmdline of the default GRUB entry. If any of them contain `enforcing=0` or `selinux=0`, that explains a mismatch between `/etc/selinux/config` and runtime.

**Reading it left to right:** `/proc/cmdline` is what the running kernel saw at boot. `/etc/default/grub` is the template used to regenerate `grub.cfg`. `grubby --info=DEFAULT` shows the actual default entry's arguments. Three views of the same idea.

**The story:** A common RHCSA trip-up: the config file says `enforcing`, `setenforce 1` succeeds, but `getenforce` still shows `Permissive`. The cause is almost always a leftover `enforcing=0` on the cmdline from a previous troubleshooting session. Find it with this task and remove with `grubby --update-kernel=ALL --remove-args="enforcing=0"`.

**Expected output:**

```text
BOOT_IMAGE=(hd0,gpt2)/vmlinuz-5.14.0-503.el9.x86_64 root=/dev/mapper/rhel-root ro crashkernel=auto resume=/dev/mapper/rhel-swap rhgb quiet
GRUB_CMDLINE_LINUX="crashkernel=auto resume=/dev/mapper/rhel-swap rhgb quiet"
args="ro crashkernel=auto resume=/dev/mapper/rhel-swap rhgb quiet"
```

**Switches**

| Token | Meaning |
|---|---|
| `/proc/cmdline` | What the running kernel was booted with |
| `/etc/default/grub` | Template for the GRUB config generator |
| `grubby` | Read/modify GRUB entries without hand-editing `grub.cfg` |
| `enforcing=0` | Boot SELinux in permissive mode (loaded but lenient) |
| `selinux=0` | Boot with policy **not loaded** (disabled-equivalent) |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Found `enforcing=0` on cmdline | `sudo grubby --update-kernel=ALL --remove-args="enforcing=0"` then reboot |
| Found `selinux=0` on cmdline | `sudo grubby --update-kernel=ALL --remove-args="selinux=0"` then reboot — also schedule a relabel with `sudo touch /.autorelabel` |
| `grubby` not installed | `sudo dnf install -y grubby` |

---

### Task 6 — Capstone: take a permissive box to persistent enforcing

**Task statement:** *"This RHEL 9 system was handed to you in permissive mode. Switch it to enforcing immediately, make the change persist across reboot, verify that runtime, config file, and kernel cmdline all agree, and produce a single line of evidence a grader can read."*

**Purpose:** Execute the full exam-style answer end-to-end on one spine, then verify it the way an RHCSA grader would.

```bash
sudo -i
setenforce 0
getenforce

setenforce 1
sed -i.bak 's/^SELINUX=.*/SELINUX=enforcing/' /etc/selinux/config

echo "=== EVIDENCE ==="
getenforce
grep ^SELINUX= /etc/selinux/config
sestatus | grep -E '^(Current mode|Mode from config file)'
grep -Eo 'enforcing=[0-9]|selinux=[0-9]' /proc/cmdline || echo "no boot override"
echo "=== END EVIDENCE ==="
```

**Human-Readable Breakdown:** Become root, simulate the "permissive starting state," fix the runtime with `setenforce 1`, persist with an in-place `sed`, then print a clearly labeled evidence block a grader (or a teammate on a ticket) can read in three seconds.

**Layer stack you fixed:**

```text
/proc/cmdline                ← checked: no `enforcing=0` override
/etc/selinux/config          ← written: SELINUX=enforcing (persistent)
/sys/fs/selinux/enforce      ← written: 1 (runtime)
sestatus output              ← matches: Current mode and Mode from config file both enforcing
```

**The story:** This is the **two-minute exam answer.** Spine: `setenforce 1` for the runtime, `sed -i` on `/etc/selinux/config` for the persistence, `sestatus` for the verification. Three steps, deterministic, repeatable. Practice it until you can type it without thinking — the exam clock rewards muscle memory.

**Expected verification output:**

```text
Permissive
=== EVIDENCE ===
Enforcing
SELINUX=enforcing
Current mode:                   enforcing
Mode from config file:          enforcing
no boot override
=== END EVIDENCE ===
```

**Cleanup**

```bash
# Restore the system to a known-good baseline for the next lab.
# (We leave SELinux enforcing — that is the desired RHCSA baseline.)
sudo cp /etc/selinux/config.bak /etc/selinux/config 2>/dev/null || true
sudo setenforce 1
sestatus | grep -E '^(Current mode|Mode from config file)'
exit
```

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `Current mode` is `enforcing` but `Mode from config file` is not | `sed` did not write — re-check the file with `cat /etc/selinux/config` |
| `setenforce 1` returns silently but mode unchanged | Kernel cmdline `enforcing=0` — see Task 5 cleanup |
| `sed` left a stray `SELINUX=enforcing` on a comment line | Edit by hand: `vi /etc/selinux/config` and ensure only one assignment line is non-comment |
| Evidence block shows `Disabled` | Policy is unloaded — set `SELINUX=permissive` first, reboot with `touch /.autorelabel`, then go to `enforcing` |

---

## 🔍 SELinux Mode Decision Guide

```
Need to change the SELinux mode?
  │
  ├── "Right now — for the rest of this boot"
  │       └── ✅ setenforce 0   (permissive)
  │       └── ✅ setenforce 1   (enforcing)
  │
  ├── "Across reboots — the persistent answer"
  │       └── ✅ edit /etc/selinux/config  (SELINUX=enforcing)
  │       └── ✅ verify with sestatus
  │
  ├── "I am debugging an app that breaks"
  │       └── ✅ setenforce 0  → reproduce  → check /var/log/audit/audit.log
  │       └── ❌ NOT permanent disable — that hides future denials
  │
  ├── "Policy is not loaded at all (Disabled)"
  │       └── ✅ SELINUX=permissive, touch /.autorelabel, reboot
  │       └── ✅ then switch to enforcing once relabel completes
  │
  └── "Mode looks wrong despite my edits"
          └── ✅ check /proc/cmdline for enforcing=0 or selinux=0
          └── ✅ grubby --update-kernel=ALL --remove-args="enforcing=0"
```

---

## ✅ Lab Checklist (6 Tasks)

- [ ] 01 Inspect baseline with `getenforce`, `sestatus`, and `/etc/selinux/config`
- [ ] 02 `setenforce 0` to permissive and observe the runtime vs config mismatch
- [ ] 03 `setenforce 1` back to enforcing and verify three independent sources agree
- [ ] 04 Persist `enforcing` to `/etc/selinux/config` with backup and `sed -i`
- [ ] 05 Check `/proc/cmdline` and `grubby` for boot-time overrides
- [ ] 06 Capstone — runtime + persistent + cmdline aligned with a single evidence block

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| Only `setenforce 1`, no config edit | Reverts on reboot | Always pair runtime fix with `/etc/selinux/config` edit |
| Edited `/etc/sysconfig/selinux` directly | Looks fine but other tools read `/etc/selinux/config` | Edit `/etc/selinux/config` (it is the canonical path) |
| Wrote `SELINUX=disabled` to "fix it fast" | Next reboot triggers full relabel | Use `permissive` for debugging, never `disabled` |
| Left `enforcing=0` on kernel cmdline | `setenforce 1` "works" but boot still permissive | Remove with `grubby --update-kernel=ALL --remove-args="enforcing=0"` |
| Confused `SELINUX=` and `SELINUXTYPE=` | Wrong line edited | `SELINUX=` is mode; `SELINUXTYPE=` is policy package |
| Typo `SELINUX=enforceing` | Kernel refuses on next boot, falls back | Use `sed` substitution to avoid hand typos |
| No backup before `sed -i` | Lost original file | `sed -i.bak` or `cp file file.bak` first |
| Ran `getenforce` and assumed config matched | Hidden mismatch | Always `sestatus` for two-line truth |

---

## 🎯 Career & Interview Strategy

**RHCSA candidate**
- Drill the spine: `setenforce 1` + edit `/etc/selinux/config` + `sestatus`. Three commands, one transaction. If your fingers cannot do it in under thirty seconds, practice until they can.

**RHCE candidate**
- The Ansible task `ansible.posix.selinux: { policy: targeted, state: enforcing }` writes both runtime and persistent in one declarative step. Be ready to explain the underlying two-write operation in an interview.

**SRE / Platform interview**
- "How do you triage a service that started failing after a security patch?" — set `permissive`, reproduce, harvest `/var/log/audit/audit.log`, generate a policy module with `audit2allow`, return to `enforcing`. Never the disable lever.

**DevOps**
- Bake `SELINUX=enforcing` into every base image. Add a CI lint that `grep -q '^SELINUX=enforcing' /etc/selinux/config` on any artifact you publish.

**AI / MLOps**
- Compliance audits will flag any node running `permissive` or `disabled`. Document the runtime + config alignment in your hardening baseline.

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| Lab 79 — Viewing SELinux Contexts | The next step after confirming `enforcing` — what contexts is policy actually applying? |
| Lab 80 — Temporary Context Changes | `chcon` only works while policy is loaded (any mode except `disabled`) |
| Lab 81 — Persistent Context Restoration | `semanage fcontext` + `restorecon` are the durable counterpart |
| Lab 82 — Toggling SELinux Booleans | Boolean toggles also require policy loaded |
| Lab 84 — Troubleshooting SELinux | Permissive mode is the diagnostic lever this lab unlocks |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
