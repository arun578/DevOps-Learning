# The Complete Guide to Linux User Privileges
### From Absolute Beginner to Professional — Everything You Need to Understand `su`, `sudo`, and the Linux Permission Model

#linux #devops #security #sysadmin #beginners

---

> **Who this is for:** Anyone who has ever typed `sudo` and wondered what actually happens, been confused why `su` asks for one password and `sudo su` asks for another, or wanted to finally understand Linux permissions properly instead of copy-pasting commands from the internet.
>
> **Promise:** Read this top to bottom and you will understand the *entire* Linux privilege system — with zero hand-waving. Every term is explained the first time it appears. Every concept has a real-world analogy. Nothing is assumed.

---

## Table of Contents

1. Foundation — Users, Root, and Why Permissions Exist
2. The Permission Model — rwx, Owners, and Groups
3. Switching Users — su
4. Modern Privilege Escalation — sudo
5. Resolving All Common Confusion
6. Security & Risks
7. Best Practices
8. Quick Reference & Golden Rules

---

## 1. Foundation

### What Is a User?

A **user** is simply an identity the computer recognises. When you log in, Linux needs to know *who you are* so it can decide *what you're allowed to do*.

```
Real world:            Linux:
──────────             ──────
Your employee ID   →   Your username (e.g. arun)
Your ID number     →   Your UID (User ID number)
Your department    →   Your GID (Group ID number)
```

Every user has a **UID** — a unique number. Humans see names; the system works with numbers.

```
username: arun    →    UID: 1000
username: john    →    UID: 1001
username: root    →    UID: 0      ← special!
```

### What Is Root?

**Root** is the all-powerful administrator account. Its UID is always `0`, and the Linux kernel gives UID 0 **unlimited power** — it can read any file, kill any process, and change anything on the system.

```
┌─────────────────────────────────────────┐
│  root (UID 0)                            │
│  ├── can read/write/delete ANY file      │
│  ├── can install/remove software         │
│  ├── can start/stop any service          │
│  └── can destroy the entire system       │
├─────────────────────────────────────────┤
│  Regular users (UID 1000+)               │
│  ├── own their home directory only       │
│  ├── cannot touch system files           │
│  └── limited, safe, contained            │
└─────────────────────────────────────────┘
```

> **Analogy:** Root is the *master key* to an entire building. A regular user only has the key to their own office.

### Why Do Permissions Exist? (The Origin Story)

In **1969**, Unix was born at Bell Labs. Back then, one giant, expensive computer was **shared by dozens of people** at once, all connected through separate terminals.

```
        ┌──────────────────────────────┐
        │   One giant mainframe (1969)  │
        └──────────────┬───────────────┘
                       │
     ┌─────────────────┼─────────────────┐
     │                 │                 │
  Alice's           Bob's            Charlie's
  terminal          terminal         terminal
```

This created an obvious problem:

```
Without permissions:
  Bob could read Alice's private research
  Alice could delete Bob's payroll data
  Anyone could break the whole shared machine
```

So Unix's designers built a system that asks **three questions before every single action**:

```
1. WHO are you?            (identity — your UID)
2. WHAT are you touching?  (ownership — who owns the file)
3. Are you ALLOWED?        (permission bits — rwx)
```

This model — invented over 50 years ago — still runs every Linux server on the planet today.

> ✅ **Checkpoint:** You now understand that Linux is fundamentally a multi-user system that checks *identity* before *every* action, and that root (UID 0) sits above all rules.

---

## 2. The Permission Model

### Every File Has Two Owners and Three Permission Sets

Run `ls -l` and you'll see something like this:

```
$ ls -l notes.txt
-rw-r--r-- 1 arun developers 1024 Jul 03 10:00 notes.txt
```

Let's decode every part:

```
-rw-r--r--  1  arun  developers  1024  Jul 03 10:00  notes.txt
│└┬┘└┬┘└┬┘     │     │
│ │  │  │      │     └── group owner (the "developers" group)
│ │  │  │      └──────── user owner (the user "arun")
│ │  │  └── OTHER's permissions (everyone else): r--
│ │  └───── GROUP's permissions: r--
│ └──────── OWNER's permissions: rw-
└────────── file type (- = regular file, d = directory)
```

So a file has:
- **One user owner** (here, `arun`)
- **One group owner** (here, `developers`)
- **Three permission sets**: for the *owner*, for the *group*, and for *others* (everyone else)

### The Three Permissions: r, w, x

```
r = read     w = write     x = execute
```

But here's a crucial detail beginners miss — **they mean different things for files vs directories:**

```
             FILES                    DIRECTORIES
             ─────                    ───────────
r (read)     view file contents       list what's inside (ls)
w (write)    modify the file           create/delete files inside
x (execute)  run it as a program       enter the directory (cd)
```

> **Analogy for a directory:**
> - `r` = a **window** — you can see what's inside
> - `x` = the **door** — you can walk in and reach the files
> - `w` = permission to **add or remove furniture** inside

You need `x` to actually enter a folder — even if you can "see" its contents with `r`.

### Numeric (Octal) Notation

Instead of `rwx`, Linux often uses numbers. Each permission has a value:

```
r = 4
w = 2
x = 1

Add them up per set:

rwx = 4+2+1 = 7
rw- = 4+2+0 = 6
r-x = 4+0+1 = 5
r-- = 4+0+0 = 4
```

So permissions get written as three digits — one for owner, group, other:

```
rwx r-x r--
 7   5   4    →  754

Most common ones you'll see:
644  →  rw-r--r--   normal files (owner edits, everyone reads)
755  →  rwxr-xr-x   programs & directories
600  →  rw-------   private files (owner only)
700  →  rwx------   private directories (owner only)
777  →  rwxrwxrwx   EVERYONE full access ← dangerous!
```

### The Commands That Change Permissions & Ownership

**`chmod` — change permissions**

```bash
# Numeric style (precise)
chmod 755 script.sh        # rwxr-xr-x
chmod 644 notes.txt        # rw-r--r--
chmod 600 secret.key       # rw-------

# Symbolic style (readable)
chmod u+x script.sh        # add execute for user (owner)
chmod g-w file.txt         # remove write from group
chmod o=r file.txt         # set others to read-only exactly
chmod a+r file.txt         # add read for all (a = all)

# Recursive — apply to a folder and everything inside
chmod -R 755 /var/www/
```

```
Symbolic cheat:
u = user (owner)   g = group   o = other   a = all
+ = add            - = remove  = = set exactly
```

**`chown` — change ownership**

```bash
chown arun file.txt              # change user owner
chown arun:developers file.txt   # change user AND group
chown -R appuser:appgroup /opt/app/   # recursive
```

**`chgrp` — change group only**

```bash
chgrp developers file.txt
```

### `umask` — Default Permissions for New Files

When you create a new file, what permissions does it get? Two facts answer this completely.

**Fact 1 — new files don't start from zero. They start from a fixed maximum:**

```
New files:       666 (rw-rw-rw-)   ← never execute by default, for safety
New directories: 777 (rwxrwxrwx)
```

**Fact 2 — umask is a TAKE-AWAY list** applied to that maximum before you receive the file. It never adds anything; it only removes.

> **Analogy — the buffet plate:** the kitchen always prepares a full plate (`666`/`777`). Your umask is the note that says *"remove these items before serving."*

Read umask digit by digit — the same `r=4 w=2 x=1` code you already know, but here each digit means **what to REMOVE**, in owner-group-others order:

```
umask 022:
  owner:  remove 0 → nothing
  group:  remove 2 → write
  others: remove 2 → write

  files:  666 → 644 (rw-r--r--)
  dirs:   777 → 755 (rwxr-xr-x)

umask 077:
  owner:  remove nothing
  group:  remove 7 → everything
  others: remove 7 → everything

  files:  600 (private)
  dirs:   700 (private)
```

> **⚠️ Why "subtraction" is the wrong mental model:** try `umask 033` ("remove w and x from group and others"). Subtraction predicts `666 − 033 = 633`. The real result is `644` — because a plain file *never had* `x` to begin with. **You can't remove food that isn't on the plate.** umask switches bits OFF; it never goes below zero on a bit that wasn't there.

**Self-test:** what does `umask 027` give? — *Files `640` (group loses write, others lose everything), directories `750`.*

```bash
umask              # show current (e.g. 0022)
umask 077          # stricter: files=600, dirs=700 (private)
```

### Special Permission Bits (Intermediate)

The basic `rwx` model is powerful, but it cannot solve **three everyday problems**. Each special bit was invented to fix exactly one of them. Learn them as *problem → solution* and they will never confuse you again.

> **🔑 The missing piece first:** every program you run carries **YOUR identity card (UID)**. Whatever you can't do, your programs can't do either. That's the default rule — and each special bit bends it in exactly one small, safe way:
>
> ```
> setuid  →  the bank clerk    (program borrows its OWNER's card)
> setgid  →  the team stamp    (folder stamps files with ITS group)
> sticky  →  the coat check    (add freely, remove only your own)
> ```

---

**Problem 1: "I need to change MY password — but the password file belongs to root."**

Your password lives in `/etc/shadow`, which only root may write:

```
$ ls -l /etc/shadow
-rw------- 1 root root 1234 Jul 03 09:00 /etc/shadow
```

So how can *you* run `passwd` and successfully change your own password? Under the normal rules, the moment `passwd` tries to write to `/etc/shadow` as *you*, it would be refused.

**Solution: SETUID** — a bit placed on a *program* that says:

> *"Whoever runs me, run me with the powers of my OWNER — not theirs."*

```
$ ls -l /usr/bin/passwd
-rwsr-xr-x 1 root root 68208 /usr/bin/passwd
    ↑
    s where owner's x would be = setuid is ON
```

`passwd` is owned by root, so when you run it, it temporarily *becomes root* — just long enough to update your password — then exits. You borrowed root's power for one tightly-scoped task, without ever knowing root's password.

> **Analogy — the bank clerk:** you can't enter the vault, but you can ask the clerk. The clerk is authorized, walks in, updates *your* record, walks out. `passwd` is the clerk; the `s` is its badge of authority.

```bash
chmod u+s program      # symbolic: set the setuid bit
chmod 4755 program     # numeric: the leading 4 = setuid
```

---

**Problem 2: "Files in our team folder keep belonging to the wrong group."**

Normally, every file you create is group-owned by *your* primary group. In a shared folder that's a mess:

```
/shared/team/
  report.txt   arun  arun        ← oops, group "arun", not "developers"
  plan.txt     john  john        ← oops again
```

Teammates in the `developers` group can't edit each other's files, because the files never belong to the team's group.

**Solution: SETGID on a directory** — a bit that says:

> *"Every file created inside me inherits MY group — not the creator's."*

```
$ ls -ld /shared/team
drwxrwsr-x 2 root developers 4096 /shared/team
      ↑
      s where group's x would be = setgid is ON
```

Now every new file automatically lands in the `developers` group. The folder manages itself.

> **Analogy — the team stamp:** normally every file gets stamped with *your personal* group. A setgid folder overrides the stamp: whatever anyone drops in gets **the folder's** stamp instead.

```bash
chmod g+s /shared/team    # symbolic: set the setgid bit
chmod 2775 /shared/team   # numeric: the leading 2 = setgid
```

*(Setgid also exists on programs — "run with the file's group" — but the directory use is what you'll actually meet in practice.)*

---

**Problem 3: "Our shared folder lets anyone delete anyone's files."**

`/tmp` must be writable by *everyone* — every program dumps temp files there. But "write access to a directory" includes *deleting files inside it*. So under the normal rules, any user could delete your temp files (or a hacker could delete everyone's).

**Solution: STICKY BIT** — a bit on a shared directory that says:

> *"Anyone may create files here, but only a file's OWNER may delete it."*

```
$ ls -ld /tmp
drwxrwxrwt 10 root root 4096 /tmp
         ↑
         t where others' x would be = sticky bit is ON
```

> **Analogy — the coat check:** everyone may hang a coat (create files), but you only get back the coat with *your* ticket — only a file's owner may remove it.

```bash
chmod +t /shared/dropbox     # symbolic: set the sticky bit
chmod 1777 /shared/dropbox   # numeric: the leading 1 = sticky
```

---

**The special bits at a glance:**

| Bit | Where it shows | Applies to | Set with | Classic example |
|---|---|---|---|---|
| setuid | `s` in owner's `x` spot | programs | `chmod u+s` / `4755` | `/usr/bin/passwd` |
| setgid | `s` in group's `x` spot | directories (and programs) | `chmod g+s` / `2775` | `/shared/team` |
| sticky | `t` in others' `x` spot | shared directories | `chmod +t` / `1777` | `/tmp` |

**Reading the numeric form:** permissions can have a *fourth*, leading digit: `4` = setuid, `2` = setgid, `1` = sticky (add them to combine). So `4755` = setuid + `755`, and `2775` = setgid + `775`.

> **⚠️ Gotcha — capital `S` or `T`:** a lowercase `s`/`t` means *bit on AND execute on*. A **capital** `S`/`T` means the special bit is set but the underlying execute permission is *missing* — which is almost always a mistake worth investigating:
>
> ```
> -rwSr--r--   setuid on, but owner can't execute → broken/suspicious
> drwxrwxrwT   sticky on, but others can't enter → probably misconfigured
> ```

> **🔐 Security note:** setuid programs are a favourite target for attackers — each one is a door that leads to root. Professionals audit them: `find / -perm -4000 -type f 2>/dev/null` lists every setuid program on the system. Fewer is better.

**Self-test (answer before reading on):**

1. `chmod 1777 /shared/dropbox` — what does the `1` do, and who can delete files inside?
2. Why does `passwd` need setuid, but `ls` doesn't?

*Answers: (1) it sets the sticky bit — anyone can create files, but only each file's owner can delete it. (2) `ls` only reads things you already may read, so your own identity card suffices; `passwd` must write a root-only file, so it must borrow root's card.*

> ✅ **Checkpoint:** You now understand file ownership, the meaning of `rwx` for both files and directories, numeric notation, and the core commands (`chmod`, `chown`, `umask`) — plus the three special bits, each as the solution to a real problem: setuid (borrow the owner's power), setgid (folders that keep the team's group), sticky (shared folders where only owners delete).

---

## 3. Switching Users — `su`

### What `su` Means

`su` stands for **Switch User** (not "superuser" — a common myth). Its job is to let you become a different user.

```
su          → switch to root (root is the default)
su john     → switch to the user "john"
su          is short for  su root
```

### The Golden Rule of `su`

```
su <username>  asks for  THAT USERNAME's password.

su root  → root's password
su john  → john's password
su       → root's password (root is default)
```

**Why?** The philosophy of `su` is *"prove you ARE that person by knowing their secret."* It doesn't care who you are — only whether you know the target user's password.

```bash
$ su john
Password:          ← wants JOHN's password
                     (not yours, not root's)
```

### The One Big Exception — Root Switches Freely

If you are **already root**, `su` to anyone needs **no password at all**:

```bash
root@server:~# su john
john@server:~$        ← no password asked!
```

**Why?** Root already owns the entire system. The kernel trusts UID 0 unconditionally — root never has to prove anything.

> **Remember this** — it's the key to understanding `sudo su` later.

### The `-` Flag: Login vs Non-Login Shell

This tiny flag causes enormous confusion. Here's the truth:

```
su          →  switch identity, but KEEP your current environment
su -        →  switch identity AND start fresh, like a real login
```

The `-` is shorthand for `--login`. It's the difference between a **login shell** and a **non-login shell**:

```
┌──────────────────────────────────────────────────┐
│  LOGIN SHELL (su -)                               │
│  Like physically logging in as that user:         │
│  • Loads their config files (.bash_profile, etc)  │
│  • Sets a clean, correct environment              │
│  • Moves you to their home directory              │
└──────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────┐
│  NON-LOGIN SHELL (su)                             │
│  Just swaps your identity badge:                  │
│  • Keeps YOUR current environment variables       │
│  • Keeps you in your current directory            │
│  • Can carry your settings into the new user      │
└──────────────────────────────────────────────────┘
```

> **Analogy:**
> - `su -` = go home, shower, change into that person's clothes, arrive fresh
> - `su` = throw their jacket over your own clothes — you look like them, but you're still carrying your own stuff

```bash
$ su -              # lands in /root, clean root environment
root@server:~# pwd
/root

$ su                # stays where you were, your env carried over
root@server:/home/arun# pwd
/home/arun
```

> ✅ **Checkpoint:** You now understand that `su` asks for the *target user's* password, that root switches to anyone freely, and that the `-` flag means "start a clean login shell" versus keeping your existing environment.

---

## 4. Modern Privilege Escalation — `sudo`

### Why `sudo` Was Invented (The History That Makes It Click)

In the early Unix world, the **only** way to become root was `su` — which meant **everyone who needed admin access had to know root's password.**

```
The "su era" problem:

  Admin team of 10 people
  All 10 share ONE root password
        │
        ├── One person leaves? Change password, tell 9 people
        ├── Someone breaks something? No record of who
        └── Everyone has ALL power or NONE — no middle ground
```

In **1980**, at the State University of New York at Buffalo, `sudo` was created to fix exactly this. The idea:

```
"Don't share root's password at all.
 Instead:
   1. Each person uses THEIR OWN password
   2. A central list decides who can do what
   3. Every action gets logged"
```

`sudo` means **Substitute User DO** — "do this command as another user (root by default)."

```
su era:                        sudo era:
──────                         ────────
One shared root password       Everyone uses own password
No accountability              Full audit log of every command
All-or-nothing access          Granular: "john can only restart nginx"
Leaver → change password       Leaver → remove from the list
```

### Why `sudo` Asks for YOUR Password, Not Root's

This is the single most important distinction to internalise:

```
su    → "prove you ARE root"     → wants ROOT's password
sudo  → "prove YOU are you, and  → wants YOUR password
         let me check if you're
         on the allowed list"
```

`sudo` never needs root's password. It verifies *your* identity, then checks whether *you're permitted*.

### How `sudo` Works Internally — The Two Gates

```
You type: sudo systemctl restart nginx
                │
                ▼
        ╔═══════════════════╗
        ║   GATE 1          ║
        ║   Are you on the  ║
        ║   allowed list?   ║   ← the /etc/sudoers file
        ╚═════════╤═════════╝
                  │
         NO ──────┴────── YES
          │                │
          ▼                ▼
     ┌─────────┐    ╔═══════════════════╗
     │ REJECTED│    ║   GATE 2          ║
     │ + logged│    ║   Is YOUR password║
     └─────────┘    ║   correct?        ║
                    ╚═════════╤═════════╝
                              │
                     correct  │
                              ▼
                       Command runs as root ✅
```

**Gate 1 — The sudoers file.** Not every user can use `sudo`. Permission is stored in `/etc/sudoers`:

```
# Format:  WHO   WHERE=(AS_WHOM)   WHAT

arun      ALL=(ALL:ALL)  ALL                    # arun: full sudo
deploy    ALL=(root)     /usr/bin/systemctl     # deploy: only systemctl
%sudo     ALL=(ALL:ALL)  ALL                    # anyone in "sudo" group
%wheel    ALL=(ALL:ALL)  ALL                    # anyone in "wheel" group (RHEL)
```

If you're not listed (directly or via a group like `sudo`/`wheel`), sudo refuses — **your password won't even matter.**

> **📌 Platform note — the admin group has different names:**
> ```
> Ubuntu / Debian         →  sudo   group   (%sudo)
> RHEL / CentOS / Fedora  →  wheel  group   (%wheel)
> macOS / BSD             →  admin / wheel  group
> ```
> So `%wheel ALL=(ALL:ALL) ALL` on RHEL and `%sudo ALL=(ALL:ALL) ALL` on Ubuntu mean exactly the same thing — "anyone in the admin group gets full sudo." Check which group *you* belong to with `groups` or `id`.

**The `/etc/sudoers.d/` directory — modular rules.** Modern systems rarely put everything in one giant `sudoers` file. Instead, the main file ends with a line like `@includedir /etc/sudoers.d`, which pulls in every rule file from that directory:

```
/etc/
├── sudoers          ← main file (read-only, 440, edit via visudo)
└── sudoers.d/       ← directory (755) holding extra rule files
    ├── deploy_user      # rules for the deploy account
    ├── monitoring       # rules for a monitoring tool
    └── 90-cloud-init    # rules added automatically by cloud setup
```

```
Why split them up?
  • Each app or account gets its own small, self-contained file
  • Provisioning tools (Ansible, cloud-init) can drop in a file
    without risking edits to the master sudoers
  • Easier to audit and to remove ("delete the file" vs "find
    and edit the right line in a 200-line file")

Notice the permissions:
  sudoers      → 440 (r--r-----)  read-only, no write even for root
  sudoers.d/   → 755 (rwxr-xr-x)  traversable, but the rule FILES
                                  inside it are each locked to 440
```

Even root has **no write bit** on `sudoers` — a deliberate safeguard so a typo or a compromised process can't silently rewrite who gets root. To edit it you use `visudo`, which handles the write temporarily *and* validates the syntax before saving. Edit files under `sudoers.d/` the same safe way: `sudo visudo -f /etc/sudoers.d/deploy_user`.

```bash
# Check what YOU are allowed to do:
sudo -l
```

**Gate 2 — Your password**, with a twist: the timestamp cache.

### The Timestamp Cache (The 15-Minute Rule)

Ever noticed sudo *sometimes* asks for your password and *sometimes* doesn't? That's the cache.

```
10:00  sudo ...   → asks password → remembers you for 15 min
10:05  sudo ...   → no password (still within 15 min)
10:14  sudo ...   → no password (still within window)
10:16  sudo ...   → asks again (window expired)

sudo -k   → forget me now (force password next time)
sudo -v   → refresh the 15-minute timer
```

### Reading `sudo -l` — What Your Permissions Actually Look Like

`sudo -l` (list) shows exactly what sudo will and won't let you do. Here's a real example (annotated):

```
$ sudo -l

Matching Defaults entries for root on this-machine:
    env_reset, env_keep+="LANG LC_ALL ...", env_keep+=SSH_AUTH_SOCK,
    env_keep+="EDITOR VISUAL", env_keep+="HOME MAIL",
    lecture_file=/etc/sudo_lecture, !log_allowed

User root may run the following commands on this-machine:
    (ALL) ALL
```

**The Defaults block — how sudo handles the environment:**

```
env_reset          → THE clean-environment switch. sudo wipes
                     the environment before running the command.
                     This is the mechanism that makes sudo -i safe.

env_keep+="..."    → the WHITELIST of exceptions. env_reset removes
                     everything EXCEPT these named variables (locale
                     settings, your editor, SSH agent socket, etc.)

                     Crucially, dangerous ones are NOT whitelisted:
                       LD_PRELOAD → wiped ✅
                       PATH       → reset to a trusted value ✅

lecture_file=...   → where the "with great power..." warning text
                     lives (the sudo_lecture file)

!log_allowed       → the "!" NEGATES the setting; here, allowed
                     commands aren't being logged (a macOS default;
                     on production RHEL you'd normally want logging ON)
```

**The permissions block — what you can run:**

```
(ALL) ALL
 │     │
 │     └── WHAT commands: ALL (any command)
 └── AS WHICH user: ALL (any user, including root)

= unlimited sudo access

If a line instead read:
(root) /usr/bin/systemctl restart nginx
 → you could ONLY restart nginx, ONLY as root — nothing else.
```

> **Why might `(ALL) ALL` appear twice?** Because you can match *multiple* rules at once — e.g. a direct entry in `sudoers` AND membership in the admin group (`%admin`/`%wheel`/`%sudo`). sudo lists every matching grant, even when they overlap. It's not an error — it's sudo being transparent about *why* you have the access you do.

> ✅ **Checkpoint:** You now understand *why* sudo exists, why it uses *your* password, the two gates (sudoers list + password), the 15-minute cache, how modular `sudoers.d/` rules work, and how to read your own permissions and environment rules with `sudo -l`.

---

## 5. Resolving All Common Confusion

Now we tackle the exact questions that trip everyone up.

### The Big One: `su` vs `sudo su` — Why Different Passwords?

Watch the prompts carefully — they literally tell you who's asking:

```
$ su
Password:                          ← plain prompt = ROOT's password
                                     (su verifying you ARE root)

$ sudo su
[sudo] password for arun:          ← "[sudo]" prefix = YOUR password
                                     (sudo verifying who you are)
```

Here's *why* `sudo su` works, step by step:

```
sudo  su
 │     │
 │     └── Step 2: su runs — but it's now running AS ROOT
 │                 (sudo already elevated it)
 │                 su defaults to "become root"
 │                 → but ROOT switching to root needs NO password
 │                 → so su asks nothing
 │
 └──────── Step 1: sudo elevates to root
                   → asks YOUR password (Gate 2)
                   → checks the sudoers list (Gate 1)
```

So the **only** password in `sudo su` is *yours*, collected by sudo in Step 1. The `su` in Step 2 is free because root switches users without a password.

```
┌─────────────────────────────────────────────────────┐
│  su         → asks ROOT's password (no sudo involved) │
│  sudo su    → asks YOUR password (sudo does the auth) │
└─────────────────────────────────────────────────────┘
```

### `sudo -i` vs `sudo su` vs `sudo su -` vs `su -`

All four can land you at a root shell, but they differ in three separate ways: **authentication**, **environment**, and **where you end up.**

| Command | Authentication | Environment | Landing Dir | Shell Type |
|---|---|---|---|---|
| `su -` | root's password | **clean** ✅ | `/root` | login |
| `su` | root's password | dirty ⚠️ | current dir | non-login |
| `sudo -i` | **your** password | **clean** ✅ | `/root` | login |
| `sudo su -` | **your** password | **clean** ✅ | `/root` | login |
| `sudo su` | **your** password | dirty ⚠️ | current dir | non-login |

**Reading the table:**
- **Authentication** — `su` family uses root's password; `sudo` family uses yours.
- **Environment** — anything with `-` (login shell) gives a clean environment; without it, your current environment leaks in.
- **Result** — clean login shells drop you in `/root`; non-login shells keep you where you were.

```
Best choice for interactive root work:  sudo -i
  → your password (audited), clean environment, lands in /root

Acceptable alternative:  sudo su -
  → same clean result, just an extra step

Avoid for serious work:  sudo su
  → drags your environment into the root session (see Section 6 why)
```

### Why Plain `su` Often "Fails" on Modern Systems — Root Is Locked By Design

On Ubuntu, Debian, and cloud VMs (GCP, AWS), you'll often see:

```bash
$ su
Password:
su: Authentication failure
```

You typed a correct password — so why did it fail? Because on these systems, **the root account has no password set at all** (it's *locked*). There's literally no password that can match.

```bash
# Check root's status:
$ sudo passwd -S root
root L 2024-01-01 ...
      ↑ L = Locked — no password login possible
```

**Why do modern systems restrict root like this?** Because a usable root account is the single biggest prize on any machine. Locking it wins three ways at once:

```
1. Nothing to steal    → no root password exists to guess,
                         leak, phish, or brute-force
2. Full accountability → everyone must come through sudo,
                         so every privileged action carries
                         a real person's name in the logs
3. Least privilege     → granular sudoers rules replace
                         the all-or-nothing root login
```

Most distributions pair this with SSH refusing direct root logins (`PermitRootLogin no`), closing the remote door too. So on your cloud VM you use `sudo -i` or `sudo su`, never plain `su` — and the "Authentication failure" is a **security feature working exactly as designed, not a bug.**

### Why Root Switches to Any User With No Password

```
root@server:~# su arun
arun@server:$          ← no password!
```

Because root (UID 0) is trusted absolutely by the kernel. Asking root to "prove" it can become a lesser user would be pointless — root can already do *anything*, including reading and changing that user's password. This same rule is what makes the `su` step inside `sudo su` free.

### ⚠️ Common Misconceptions — Corrected

```
❌ MYTH: "su" means "superuser"
✅ TRUTH: "su" means "Switch User". It defaults to root,
          but can switch to anyone.

❌ MYTH: "sudo su" asks for root's password
✅ TRUTH: It asks for YOUR password. The "[sudo]" prefix on
          the prompt proves it. su itself asks nothing.

❌ MYTH: "sudo -i" and "sudo su" are the same
✅ TRUTH: sudo -i gives a CLEAN environment; sudo su keeps
          your current (potentially unsafe) environment.

❌ MYTH: "If my password works for sudo, I have root powers"
✅ TRUTH: You also need to be in the sudoers file. Password
          alone means nothing if you're not on the list.

❌ MYTH: "su failing means I typed the wrong password"
✅ TRUTH: On modern systems, root is locked with NO password —
          su simply cannot succeed. It's a feature, not a bug.
```

> ✅ **Checkpoint:** You can now confidently explain every variation of `su` and `sudo`, why the passwords differ, and why plain `su` behaves the way it does on modern systems.

---

## 6. Security & Risks

Understanding *why* `sudo -i` is safer than `sudo su` requires understanding **environment contamination**.

### Clean vs Dirty Environment

Your shell carries **environment variables** — settings held in memory (RAM) for your session, like `PATH` (where to find programs) and others.

```
sudo su   → root INHERITS your environment variables (dirty)
sudo -i   → root starts with a CLEAN, trusted environment
```

> **This isn't magic — it's the `env_reset` setting.** Remember the `env_reset` line from the `sudo -l` output in Section 4? *That* is the switch doing the cleaning. When `env_reset` is on (the default), sudo strips the environment down to a safe whitelist (`env_keep`). A login shell (`-i` / `su -`) then builds a fresh environment from root's own config. `sudo su` (no dash) skips that fresh-login step, so your variables ride along.

Why does that matter? Because some of those variables can make root run *your* code. Let's see three real attack patterns.

### Attack 1 — PATH Hijacking

`PATH` tells the shell where to look for commands. If an attacker (or even a careless setup) puts a malicious folder first in your `PATH`, `sudo su` carries it into root:

```bash
# Attacker plants a fake "ls" in a folder that's early in your PATH
/home/arun/bin/ls   ← malicious script that also steals data

# Your PATH: /home/arun/bin:/usr/bin:/bin
sudo su
ls              # runs the FAKE ls — as root!

# With sudo -i, PATH is reset to root's trusted PATH:
sudo -i
which ls        # /usr/bin/ls  ← the real one ✅
```

### Attack 2 — LD_PRELOAD Injection

`LD_PRELOAD` is a variable that forces a custom library to load *before* all others — letting it override core system functions.

```
Attacker sets in their environment:
  LD_PRELOAD=/tmp/.hidden/evil.so

evil.so redefines open() to secretly copy any file it opens.

You run:  sudo su
Root inherits LD_PRELOAD → every root command loads evil.so
  cat /etc/shadow  → passwords silently stolen
  (output looks completely normal — you never notice)

sudo -i clears LD_PRELOAD → evil.so never loads → attack fails ✅
```

### Attack 3 — `~/.bashrc` Persistence (How Code Gets Into RAM)

You might wonder: *how does an attacker get a variable into my environment in the first place?* They don't need to touch RAM directly — they write to a file that **auto-loads into RAM** every time you open a terminal.

```
Files that auto-load into your environment:
  ~/.bashrc          (every new terminal)
  ~/.bash_profile    (on login)
  ~/.profile         (on login)

Attacker only needs to append ONE line to ~/.bashrc:
  export LD_PRELOAD=/tmp/.x/evil.so

How they get that line in:
  • A malicious pip/npm package's install script
  • A "run this setup script" social-engineering trick
  • A file-upload vulnerability in a web app
```

```
DISK                    RAM                  ROOT SESSION
────                    ───                  ────────────
~/.bashrc      login    LD_PRELOAD    sudo su   root runs
(one evil  ──────────>  loaded into ────────>  evil.so with
 line)                  memory                 full privileges

sudo -i breaks this chain → environment wiped → clean root ✅
```

### The Takeaway

```
sudo su gives root's POWER but keeps YOUR environment —
and your environment was never designed to be trusted at root level.

sudo -i gives root's power AND a clean, known, trusted environment.
```

> ✅ **Checkpoint:** You understand that environment variables live in RAM, load from disk files like `~/.bashrc`, and that `sudo su` carries them into root while `sudo -i` wipes them — which is why `sudo -i` is the safer default.

---

## 7. Best Practices

### The Principle of Least Privilege

The foundational rule of all system security:

```
Give every user, process, and service the MINIMUM
access needed to do its job — nothing more.
```

```
A deploy account needs to restart one app?
  ❌ Don't give it full sudo
  ✅ Give it exactly: sudo systemctl restart myapp

An app writes logs to /var/log/myapp?
  ❌ Don't run the app as root
  ✅ Run it as its own user, owning only that directory
```

### Harden the sudoers File

```bash
# ALWAYS edit sudoers with visudo — it checks syntax before
# saving, so a typo can't lock you out of sudo entirely.
sudo visudo
```

```
# GOOD — use groups, not individual users:
%wheel   ALL=(ALL:ALL)  ALL       # RHEL/CentOS
%sudo    ALL=(ALL:ALL)  ALL       # Ubuntu/Debian

# GOOD — specific commands for automation accounts:
deploy   ALL=(root) NOPASSWD: /usr/bin/systemctl restart myapp

# GOOD — shorten the cache on sensitive servers:
Defaults timestamp_timeout=5

# BAD — never do these:
someuser ALL=(ALL) NOPASSWD: ALL   # full power, no password = no security
someuser ALL=(ALL) /usr/bin/*      # wildcards are easily bypassed
```

> **Why wildcards are dangerous:** granting `sudo vim /path/*` lets someone open vim as root and type `:!bash` to spawn a root shell. Broad command permissions almost always have an escape hatch.

### Lock the Root Account

Modern distributions — Ubuntu, Debian, and virtually every cloud image — already ship with root locked (see Section 5): no root password exists, so there is nothing to guess, leak, or brute-force, and every admin action is forced through sudo's audit trail. If you manage an older system that still has a root password, bring it up to the modern standard:

```bash
# Force everyone through sudo (and its audit trail):
sudo passwd -l root       # lock root's password
```

```bash
# Also disable direct root login over SSH:
# In /etc/ssh/sshd_config:
PermitRootLogin no
```

### Audit Everything

Every `sudo` command is logged — this is the whole point of using sudo over a shared root password.

```bash
# Ubuntu/Debian:
grep sudo /var/log/auth.log

# RHEL/CentOS:
grep sudo /var/log/secure
```

```
Example log line:
Jul 03 10:23 server sudo: arun : TTY=pts/0 ; PWD=/home/arun ;
  USER=root ; COMMAND=/bin/systemctl restart nginx
  │                              │              │
  who ran it                  as whom        what they ran
```

```bash
# Watch for failed/denied attempts (possible intrusion):
grep "sudo.*incorrect\|sudo.*NOT" /var/log/auth.log
```

### Modern vs Legacy — and Why Legacy Persists

```
LEGACY PRACTICE          WHY IT STILL SHOWS UP
───────────────          ─────────────────────
Using plain "su -"       Older admins' habit; recovery mode
Sharing root password    Old orgs without a sudo policy
"sudo su" (no dash)      Copy-pasted from old tutorials
Running apps as root     "It just works" shortcut culture
chmod 777 to "fix" it    Fastest way to stop a permission error
                         (and the fastest way to a breach)
```

Use the modern equivalents: `sudo -i` for interactive root, `sudo <command>` for one-offs, dedicated service users for apps, and least-privilege permissions instead of `777`.

> ✅ **Checkpoint:** You know the professional standards — least privilege, `visudo`, group-based sudoers, locking root, auditing logs — and can distinguish modern practice from legacy habits.

---

## 8. Quick Reference & Golden Rules

### Command Cheat Sheet

```bash
# ── Permissions ──
chmod 755 file            # set permissions numerically
chmod u+x file            # add execute for owner
chmod 4755 file           # setuid + 755  (leading 4)
chmod 2775 dir            # setgid + 775  (leading 2)
chmod 1777 dir            # sticky + 777  (leading 1)
chown user:group file     # change owner and group
umask 022                 # take-away list: files 644, dirs 755
ls -l                     # view permissions & ownership
find / -perm -4000 -type f 2>/dev/null   # audit setuid programs

# ── Switching / Elevating ──
su                        # become root (root's password)
su -                      # clean root login shell (root's password)
su - john                 # become john, clean login (john's password)
sudo command              # run one command as root (your password)
sudo -i                   # clean root login shell (your password) ★ BEST
sudo su -                 # clean root login shell (your password)
sudo su                   # root shell, dirty environment (avoid)
sudo -u john command      # run a command as john
sudo -l                   # list what YOU can run with sudo
sudo -k                   # forget cached sudo credentials now
sudo !!                   # re-run the last command with sudo

# ── Admin / Audit ──
sudo visudo               # safely edit the sudoers file
sudo passwd -S root       # check root's status (L = locked)
sudo passwd -l root       # lock the root account
grep sudo /var/log/auth.log    # audit sudo use (Debian/Ubuntu)
grep sudo /var/log/secure      # audit sudo use (RHEL/CentOS)
id                        # show your UID, GID, and groups
groups                    # show your group memberships
```

### The Golden Rules

```
1. Use "sudo -i" for interactive root work — clean and audited.
   Use "sudo <command>" for single tasks.

2. Never share the root password. Give people sudo access instead.
   (Modern systems go further: root has no password at all.)

3. Never chmod 777 in production. Grant the least access that works.

4. Always edit sudoers with visudo — never a plain text editor.

5. Run applications as their own service user, never as root.

6. Read the prompt: "[sudo] password" = your password;
   plain "Password:" = the target user's password.

7. The "-" flag means a clean login shell. Without it, your
   current environment tags along — which can be a security risk.
```

### Key Takeaways — The 5 Things to Never Forget

```
1. Linux checks WHO you are before EVERY action. Root (UID 0)
   is the one identity that bypasses all checks.

2. su uses the TARGET user's password ("prove you are them").
   sudo uses YOUR password ("prove who you are, then I'll check
   if you're allowed").

3. sudo passes two gates: the sudoers list (are you allowed?)
   and your password (are you you?). Being on the list AND
   knowing your password are both required.

4. sudo -i is safer than sudo su because it gives root a clean
   environment, blocking attacks that ride in through variables
   like PATH and LD_PRELOAD. On modern systems root is locked
   entirely — the "su failure" on your cloud VM is by design.

5. Security is least privilege + accountability. Give the minimum
   access needed, and make sure every privileged action is logged.
```
