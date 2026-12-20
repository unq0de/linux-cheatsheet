<a id="top"></a>

# Linux Command Reference

A practical reference for working on the Linux command line: everyday commands, the flags that matter, and the patterns you reach for when something breaks.

Commands are written for Bash on a modern systemd-based distribution. Most of it applies to Zsh as well. Where distributions differ, the Debian/Ubuntu form comes first.

For a better experience, check out the [interactive webpage](https://unq0de.github.io/linux-cheatsheet/).

---

## Contents

A quick way into the section you need. The reference is grouped by topic so you can scan it without working through a long list.

| Section | Topics |
|:--|:--|
| **Fundamentals** | [Conventions](#conventions) · [Getting help](#help) · [Navigation](#navigation) · [Files and directories](#files) · [Viewing and editing](#viewing) · [Searching](#searching) · [Text processing](#text) |
| **System** | [Permissions](#permissions) · [Processes and signals](#processes) · [System info and performance](#sysinfo) · [Services and logs](#services) · [Scheduling](#scheduling) · [Packages](#packages) · [Users and groups](#users) |
| **Network & storage** | [Networking](#network) · [SSH](#ssh) · [Firewall](#firewall) · [Archives and compression](#archives) · [Disks and filesystems](#disks) |
| **Shell** | [Variables and expansion](#shell) · [Redirection and pipes](#redirection) · [Scripting essentials](#scripting) · [tmux](#tmux) · [Keyboard shortcuts](#shortcuts) |
| **Reference** | [One-liners](#oneliners) · [Troubleshooting](#troubleshooting) |

---

<a id="conventions"></a>

## Conventions

| Notation | Meaning |
|---|---|
| `file`, `dir/`, `host` | Placeholders. Replace with your own values. |
| `sudo ...` | Needs root privileges. |
| `# ...` | A comment in a code block. Not part of the command. |
| `PID` | Process ID, as shown by `ps` or `pgrep`. |

Prompts (`$` for a user, `#` for root) are left out so commands can be copied directly.

[Back to top](#top)

---

<a id="help"></a>

## 1. Getting help

| Command | What it does |
|---|---|
| `man ls` | Full manual page |
| `man 5 crontab` | Manual from a specific section (5 = file formats) |
| `ls --help` | Short usage summary |
| `apropos archive` | Search manual page descriptions (same as `man -k`) |
| `type cd` | Shows whether a name is a builtin, alias, function, or file |
| `help cd` | Help for Bash builtins |
| `tldr tar` | Community examples (install the `tldr` package) |

Inside `man`, use `/term` to search, `n` for the next match, and `q` to quit.

[Back to top](#top)

---

<a id="navigation"></a>

## 2. Navigation

| Command | What it does |
|---|---|
| `pwd` | Print the current directory |
| `ls -lah` | Long listing, hidden files, human-readable sizes |
| `ls -lt` / `ls -lS` | Sort by modification time / by size |
| `cd dir` | Change directory |
| `cd` / `cd ~` | Go to your home directory |
| `cd -` | Go back to the previous directory |
| `cd ..` | Go up one level |
| `pushd dir` / `popd` | Change directory using a stack, then return |
| `tree -L 2` | Directory tree, two levels deep |
| `realpath file` | Absolute path of a file |
| `which cmd` | Path of the executable that would run |

<details>
<summary>Filesystem layout</summary>

| Path | Contents |
|---|---|
| `/etc` | System-wide configuration |
| `/home/<user>` | User home directories |
| `/root` | Home directory of root |
| `/var/log` | Log files |
| `/var/lib` | Persistent application state (databases, package data) |
| `/tmp` | Temporary files, often cleared on reboot |
| `/usr/bin`, `/usr/sbin` | Installed programs |
| `/usr/local` | Software installed manually, outside the package manager |
| `/opt` | Self-contained third-party applications |
| `/dev` | Device files (`/dev/sda`, `/dev/null`) |
| `/proc`, `/sys` | Kernel and process information, exposed as files |
| `/mnt`, `/media` | Mount points for temporary and removable media |
| `/boot` | Kernel and bootloader files |

</details>

[Back to top](#top)

---

<a id="files"></a>

## 3. Files and directories

| Command | What it does |
|---|---|
| `mkdir -p a/b/c` | Create a directory and any missing parents |
| `touch file` | Create an empty file or update its timestamp |
| `cp file copy` | Copy a file |
| `cp -a src/ dest/` | Copy a directory, keeping permissions, owners, and timestamps |
| `mv old new` | Move or rename |
| `rm file` | Delete a file |
| `rm -r dir/` | Delete a directory and its contents |
| `rmdir dir` | Delete an empty directory |
| `ln -s target link` | Create a symbolic link |
| `ln target link` | Create a hard link |
| `stat file` | Size, permissions, inode, timestamps |
| `file file` | Detect file type from its contents |
| `mktemp` / `mktemp -d` | Create a unique temporary file / directory |
| `rsync -a src/ dest/` | Copy efficiently; only transfers what changed |

<details>
<summary>Examples and notes</summary>

**Symbolic vs. hard links**

A symbolic link stores a path. It can point across filesystems and to directories, but breaks if the target moves. A hard link is a second name for the same inode. It only works within one filesystem, and the data stays until the last link is removed.

```bash
ln -s /opt/app/current/bin/app ~/bin/app   # symlink
ls -l ~/bin/app                            # shows: app -> /opt/app/current/bin/app
```

**Safer copying and deleting**

```bash
cp -i src dest              # ask before overwriting
cp --backup=numbered a b    # keep numbered backups instead of overwriting
rm -I *.log                 # ask once before deleting more than three files
```

**Trailing slashes in rsync matter**

```bash
rsync -a src/ dest/    # copies the contents of src into dest
rsync -a src  dest/    # creates dest/src
```

</details>

> **Caution:** `rm -rf` does not ask and cannot be undone. Run `ls` on the same path first, and never put a variable in it that might be empty: `rm -rf "$DIR/"` becomes `rm -rf /` when `$DIR` is unset.

[Back to top](#top)

---

<a id="viewing"></a>

## 4. Viewing and editing

| Command | What it does |
|---|---|
| `cat file` | Print a whole file |
| `less file` | Page through a file |
| `head -n 20 file` | First 20 lines |
| `tail -n 20 file` | Last 20 lines |
| `tail -f file` | Follow a file as it grows |
| `tail -F file` | Follow, and keep going if the file is rotated |
| `wc -l file` | Count lines (`-w` words, `-c` bytes) |
| `diff -u old new` | Compare two files in unified format |
| `cmp a b` | Compare binary files |
| `nano file` | Simple editor |
| `vim file` | Modal editor |

<details>
<summary>less keys</summary>

| Key | Action |
|---|---|
| `Space` / `b` | Next / previous page |
| `g` / `G` | Start / end of file |
| `/pattern` / `?pattern` | Search forward / backward |
| `n` / `N` | Next / previous match |
| `F` | Follow the file like `tail -f` (`Ctrl+C` to stop) |
| `-S` | Toggle line wrapping |
| `q` | Quit |

</details>

<details>
<summary>vim survival kit</summary>

| Keys | Action |
|---|---|
| `i` | Insert mode |
| `Esc` | Back to normal mode |
| `:w` / `:q` / `:wq` | Save / quit / save and quit |
| `:q!` | Quit without saving |
| `dd` / `yy` / `p` | Delete line / copy line / paste |
| `u` / `Ctrl+R` | Undo / redo |
| `/text` | Search |
| `:%s/old/new/g` | Replace in the whole file |
| `gg` / `G` | Start / end of file |

</details>

<details>
<summary>Reading diff -u output</summary>

```diff
--- old.txt
+++ new.txt
@@ -1,3 +1,3 @@
 unchanged line
-removed line
+added line
 unchanged line
```

The `@@ -1,3 +1,3 @@` header means: starting at line 1, three lines in the old file correspond to three lines in the new one.

</details>

[Back to top](#top)

---

<a id="searching"></a>

## 5. Searching

| Command | What it does |
|---|---|
| `find . -name "*.log"` | Find files by name (case-sensitive) |
| `find . -iname "readme*"` | Find files by name (case-insensitive) |
| `find . -type d -name node_modules` | Find directories only |
| `find . -mtime -7` | Modified in the last 7 days |
| `find . -size +100M` | Larger than 100 MB |
| `find . -empty` | Empty files and directories |
| `grep -rn "text" dir/` | Search file contents recursively, with line numbers |
| `grep -rl "text" dir/` | Only list files that match |
| `locate nginx.conf` | Fast name lookup in a prebuilt index (`sudo updatedb` to refresh) |
| `whereis bash` | Binary, source, and man page locations |

<details>
<summary>find in practice</summary>

```bash
find /var/log -name "*.gz" -mtime +30                  # compressed logs older than 30 days
find . -type f -name "*.tmp" -print                    # check the list first...
find . -type f -name "*.tmp" -delete                   # ...then delete
find . -type f -name "*.sh" -exec chmod +x {} +        # run a command on every match
find . -path ./node_modules -prune -o -name "*.js" -print   # skip a directory
find / -xdev -size +500M 2>/dev/null                   # large files, stay on one filesystem
```

`-exec ... {} +` passes many files to one command. `-exec ... {} \;` runs the command once per file and is much slower.

</details>

[Back to top](#top)

---

<a id="text"></a>

## 6. Text processing

| Command | What it does |
|---|---|
| `grep -i pattern file` | Case-insensitive match |
| `grep -v pattern file` | Lines that do *not* match |
| `grep -w word file` | Match whole words only |
| `grep -E 'a\|b' file` | Extended regex (alternation, `+`, `?`) |
| `grep -o pattern file` | Print only the matching part |
| `grep -C 3 pattern file` | Three lines of context (`-A` after, `-B` before) |
| `grep -c pattern file` | Count matching lines |
| `sed 's/old/new/g' file` | Replace text in the output |
| `sed -i.bak 's/old/new/g' file` | Replace in the file, keep a `.bak` copy |
| `sed -n '10,20p' file` | Print lines 10 to 20 |
| `awk '{print $1}' file` | Print the first column |
| `awk -F: '{print $1}' /etc/passwd` | Use a custom field separator |
| `cut -d, -f2 file.csv` | Extract the second comma-separated field |
| `sort` / `sort -n` / `sort -h` | Sort alphabetically / numerically / by human sizes |
| `sort \| uniq -c` | Count identical lines |
| `tr 'a-z' 'A-Z'` | Translate characters |
| `column -t` | Align whitespace-separated output into columns |
| `jq '.items[].name' file.json` | Query JSON |
| `xargs` | Turn input lines into command arguments |

<details>
<summary>Examples</summary>

**Most frequent words in a file**

```bash
tr -s '[:space:]' '\n' < text.txt | sort | uniq -c | sort -rn | head -10
```

**awk**

```bash
awk '$3 > 100' data.txt                       # rows where column 3 is above 100
awk '{sum += $2} END {print sum}' data.txt    # sum of column 2
awk -F, 'NR > 1 {print $1, $3}' data.csv      # skip the header row
```

**Requests per IP in an access log**

```bash
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head
```

**xargs with filenames that contain spaces**

```bash
find . -name "*.tmp" -print0 | xargs -0 rm
```

**jq**

```bash
curl -s https://api.github.com/repos/torvalds/linux | jq '.stargazers_count'
jq -r '.[] | "\(.name)\t\(.version)"' packages.json
```

</details>

[Back to top](#top)

---

<a id="permissions"></a>

## 7. Permissions and ownership

```
-rwxr-x---  1 alice devs  2048 Mar 3 10:12 deploy.sh
│└┬┘└┬┘└┬┘     │     │
│ │  │  │      owner group
│ │  │  └─ others: no access
│ │  └──── group:  read, execute
│ └─────── owner:  read, write, execute
└───────── type: - file, d directory, l symlink
```

| Command | What it does |
|---|---|
| `chmod 644 file` | Set permissions numerically |
| `chmod u+x file` | Add execute for the owner |
| `chmod go-w file` | Remove write for group and others |
| `chmod -R u=rwX,go=rX dir/` | Recursive: files readable, directories enterable |
| `chown user file` | Change owner |
| `chown user:group file` | Change owner and group |
| `chown -R user:group dir/` | Change recursively |
| `chgrp group file` | Change group only |
| `umask` | Show the default permission mask |
| `getfacl file` / `setfacl -m u:alice:rw file` | Read / set ACL entries |

<details>
<summary>Octal values</summary>

Read = 4, write = 2, execute = 1. Add them per class: owner, group, others.

| Octal | Symbolic | Typical use |
|---|---|---|
| `600` | `rw-------` | Private files, SSH private keys |
| `644` | `rw-r--r--` | Regular files |
| `700` | `rwx------` | Private directories and scripts, `~/.ssh` |
| `755` | `rwxr-xr-x` | Directories, executables |
| `775` | `rwxrwxr-x` | Shared group directories |
| `777` | `rwxrwxrwx` | Avoid. Anyone can modify or replace the file. |

On a directory, `r` lists the contents, `w` creates and deletes entries, and `x` allows entering it. A directory without `x` is effectively locked.

</details>

<details>
<summary>Special bits: setuid, setgid, sticky</summary>

| Bit | Octal | On a file | On a directory |
|---|---|---|---|
| setuid | `4000` | Runs as the file's owner (e.g. `passwd`) | No effect |
| setgid | `2000` | Runs as the file's group | New files inherit the directory's group |
| sticky | `1000` | No effect | Only the owner can delete their own files (e.g. `/tmp`) |

```bash
chmod 2775 /srv/shared        # group-shared directory
chmod +t /srv/dropbox         # sticky bit
ls -ld /tmp                   # drwxrwxrwt  (the t is the sticky bit)
find / -perm -4000 2>/dev/null   # list setuid binaries (useful in audits)
```

</details>

> **Note:** `chmod -R 644 dir/` removes execute from directories and makes them unusable. Use `chmod -R u=rwX,go=rX` (capital `X` only applies to directories and already-executable files), or treat files and directories separately:
>
> ```bash
> find dir -type d -exec chmod 755 {} +
> find dir -type f -exec chmod 644 {} +
> ```

[Back to top](#top)

---

<a id="processes"></a>

## 8. Processes and signals

| Command | What it does |
|---|---|
| `ps aux` | All processes |
| `ps aux --sort=-%mem \| head` | Top memory users |
| `ps -ef --forest` | Process tree |
| `pstree -p` | Process tree with PIDs |
| `pgrep -a nginx` | Find PIDs by name |
| `top` / `htop` | Live process view |
| `kill PID` | Send SIGTERM (ask to stop) |
| `kill -9 PID` | Send SIGKILL (force stop) |
| `pkill -f "node server.js"` | Signal processes by full command line |
| `killall firefox` | Signal processes by exact name |
| `nice -n 10 cmd` | Start with lower priority |
| `renice -n 5 -p PID` | Change priority of a running process |
| `cmd &` | Run in the background |
| `jobs` / `fg %1` / `bg %1` | List / foreground / background jobs |
| `nohup cmd &` | Keep running after the terminal closes |
| `disown %1` | Detach a running job from the shell |
| `timeout 30s cmd` | Kill a command if it runs too long |
| `watch -n 2 cmd` | Re-run a command every 2 seconds |

<details>
<summary>Signals</summary>

| Signal | No. | Default use | Can be caught |
|---|---|---|---|
| `SIGHUP` | 1 | Terminal closed; many daemons reload config | Yes |
| `SIGINT` | 2 | `Ctrl+C` | Yes |
| `SIGQUIT` | 3 | `Ctrl+\`, quit with core dump | Yes |
| `SIGKILL` | 9 | Immediate termination | No |
| `SIGTERM` | 15 | Polite termination, default for `kill` | Yes |
| `SIGSTOP` | 19 | Pause | No |
| `SIGTSTP` | 20 | `Ctrl+Z` | Yes |
| `SIGCONT` | 18 | Resume a paused process | Yes |

Numbers shown are for x86 and ARM. Use names (`kill -TERM`) in scripts to stay portable.

Send SIGTERM first and give the process a few seconds to clean up. SIGKILL skips cleanup, which can leave lock files, temp files, or half-written data behind.

</details>

<details>
<summary>Job control workflow</summary>

```bash
./long_task.sh          # running in the foreground
# Ctrl+Z                -> paused
bg                      # continue in the background
jobs                    # [1]+  Running   ./long_task.sh &
fg %1                   # bring it back
```

For anything that must survive logging out, prefer a systemd service, `tmux`, or `systemd-run --user`, over `nohup`.

</details>

[Back to top](#top)

---

<a id="sysinfo"></a>

## 9. System information and performance

| Command | What it does |
|---|---|
| `uname -r` | Kernel version |
| `cat /etc/os-release` | Distribution and version |
| `hostnamectl` | Hostname, OS, kernel, hardware |
| `uptime` | Uptime and load averages (1, 5, 15 min) |
| `free -h` | Memory and swap usage |
| `nproc` / `lscpu` | CPU count / CPU details |
| `lsblk` | Block devices |
| `lspci` / `lsusb` | PCI / USB devices |
| `sudo dmesg -T` | Kernel messages with readable timestamps |
| `vmstat 1` | CPU, memory, swap, I/O every second |
| `iostat -xz 1` | Per-disk I/O utilisation (package `sysstat`) |
| `sudo iotop -o` | Processes currently doing I/O |
| `pidstat 1` | Per-process CPU usage (package `sysstat`) |
| `sudo lsof -p PID` | Files a process has open |
| `sudo strace -p PID` | System calls a process is making |

<details>
<summary>Reading free and uptime</summary>

```
               total        used        free      shared  buff/cache   available
Mem:            15Gi       4.2Gi       6.1Gi       412Mi       5.0Gi        10Gi
Swap:          2.0Gi          0B       2.0Gi
```

Look at `available`, not `free`. Linux uses spare memory as disk cache and gives it back when applications need it, so low `free` on its own is normal.

```
 14:02:11 up 12 days,  3:41,  2 users,  load average: 0.52, 0.61, 0.70
```

Load average is the number of processes running or waiting. Compare it to `nproc`: a load of 4.0 on a 4-core machine means fully busy; well above it means work is queuing.

</details>

<details>
<summary>A first look at a slow machine</summary>

```bash
uptime                    # is load high?
vmstat 1 5                # high "wa" = waiting on disk, high "si/so" = swapping
free -h                   # is memory running out?
iostat -xz 1 3            # which disk is saturated (%util)?
ps aux --sort=-%cpu | head
sudo dmesg -T | tail -30  # hardware errors, OOM kills
```

</details>

[Back to top](#top)

---

<a id="services"></a>

## 10. Services and logs (systemd)

| Command | What it does |
|---|---|
| `systemctl status nginx` | State, recent log lines, main PID |
| `sudo systemctl start` / `stop` / `restart nginx` | Control a service now |
| `sudo systemctl reload nginx` | Reload config without a restart (if supported) |
| `sudo systemctl enable --now nginx` | Start now and on every boot |
| `sudo systemctl disable --now nginx` | Stop now and not on boot |
| `systemctl is-active nginx` / `is-enabled nginx` | Scriptable state checks |
| `systemctl --failed` | Units that failed |
| `systemctl list-units --type=service` | Loaded services |
| `systemctl cat nginx` | Show the unit file and any overrides |
| `sudo systemctl edit nginx` | Create an override without touching the original |
| `sudo systemctl daemon-reload` | Reload after editing unit files |
| `journalctl -u nginx` | Logs for one service |
| `journalctl -u nginx -f` | Follow them live |
| `journalctl -b` / `-b -1` | Logs from this boot / the previous boot |
| `journalctl -p err -b` | Errors and worse since boot |
| `journalctl --since "1 hour ago"` | Time-filtered logs |
| `journalctl -k` | Kernel messages |
| `journalctl --disk-usage` | Space used by the journal |
| `sudo journalctl --vacuum-time=2weeks` | Delete journal entries older than two weeks |

<details>
<summary>Writing a simple service</summary>

`/etc/systemd/system/myapp.service`:

```ini
[Unit]
Description=My application
After=network-online.target
Wants=network-online.target

[Service]
User=myapp
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/bin/server --port 8080
Restart=on-failure
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp
journalctl -u myapp -f
```

</details>

<details>
<summary>When a service won't start</summary>

```bash
systemctl status myapp            # exit code and last log lines
journalctl -u myapp -b --no-pager # full log for this boot
systemctl cat myapp               # check the exact ExecStart and User
sudo -u myapp /opt/myapp/bin/server --port 8080   # run it by hand as the service user
```

Common causes: wrong path in `ExecStart`, missing permissions for the service user, a port already in use, or a forgotten `daemon-reload` after editing.

</details>

[Back to top](#top)

---

<a id="scheduling"></a>

## 11. Scheduling

| Command | What it does |
|---|---|
| `crontab -e` | Edit your cron jobs |
| `crontab -l` | List your cron jobs |
| `sudo crontab -u alice -l` | List another user's jobs |
| `systemctl list-timers` | systemd timers and their next run |
| `echo "cmd" \| at 22:00` | Run once at a given time |
| `atq` / `atrm 3` | List / remove pending `at` jobs |

> **Caution:** `crontab -r` deletes all your cron jobs without asking. It sits right next to `-e` on the keyboard.

<details>
<summary>Cron syntax</summary>

```
┌──────── minute        (0-59)
│ ┌────── hour          (0-23)
│ │ ┌──── day of month  (1-31)
│ │ │ ┌── month         (1-12)
│ │ │ │ ┌ day of week   (0-7, 0 and 7 are Sunday)
│ │ │ │ │
* * * * *  command
```

| Expression | Runs |
|---|---|
| `*/5 * * * *` | Every 5 minutes |
| `0 3 * * *` | Daily at 03:00 |
| `30 2 * * 1-5` | Weekdays at 02:30 |
| `0 9-17 * * 1-5` | Hourly, 09:00 to 17:00, weekdays |
| `0 0 1 * *` | First day of each month |
| `@reboot` | Once at startup |

```bash
0 3 * * * /home/alice/bin/backup.sh >> /home/alice/backup.log 2>&1
```

Cron runs with a minimal environment and `PATH`. Use absolute paths, and redirect output so failures leave a trace. [crontab.guru](https://crontab.guru) is handy for checking expressions.

</details>

<details>
<summary>systemd timer alternative</summary>

Timers log to the journal, can catch up on missed runs, and are easy to inspect. Pair a timer with a service of the same name.

`/etc/systemd/system/backup.service`:

```ini
[Unit]
Description=Nightly backup

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
```

`/etc/systemd/system/backup.timer`:

```ini
[Unit]
Description=Run backup nightly

[Timer]
OnCalendar=*-*-* 03:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now backup.timer
```

</details>

[Back to top](#top)

---

<a id="packages"></a>

## 12. Package management

| Task | Debian / Ubuntu | Fedora / RHEL | Arch | openSUSE |
|---|---|---|---|---|
| Refresh index | `apt update` | `dnf check-update` | `pacman -Sy`\* | `zypper refresh` |
| Upgrade all | `apt upgrade` | `dnf upgrade` | `pacman -Syu` | `zypper update` |
| Install | `apt install pkg` | `dnf install pkg` | `pacman -S pkg` | `zypper install pkg` |
| Remove | `apt remove pkg` | `dnf remove pkg` | `pacman -R pkg` | `zypper remove pkg` |
| Remove unused deps | `apt autoremove` | `dnf autoremove` | `pacman -Rns $(pacman -Qdtq)` | `zypper rm -u pkg` |
| Search | `apt search term` | `dnf search term` | `pacman -Ss term` | `zypper search term` |
| Package info | `apt show pkg` | `dnf info pkg` | `pacman -Si pkg` | `zypper info pkg` |
| List installed | `apt list --installed` | `dnf list --installed` | `pacman -Q` | `zypper se -i` |
| Which package owns a file | `dpkg -S /path` | `rpm -qf /path` | `pacman -Qo /path` | `rpm -qf /path` |
| Files in a package | `dpkg -L pkg` | `rpm -ql pkg` | `pacman -Ql pkg` | `rpm -ql pkg` |
| Install local file | `apt install ./f.deb` | `dnf install ./f.rpm` | `pacman -U f.pkg.tar.zst` | `zypper install ./f.rpm` |
| Clean cache | `apt clean` | `dnf clean all` | `pacman -Sc` | `zypper clean` |

All install, remove, and upgrade commands need `sudo`.

\* On Arch, avoid `pacman -Sy pkg` on its own. Installing against a refreshed index without upgrading causes partial upgrades. Use `pacman -Syu pkg`.

**Distribution-independent formats**

```bash
flatpak install flathub org.gimp.GIMP
flatpak update
snap install code --classic
snap refresh
```

[Back to top](#top)

---

<a id="users"></a>

## 13. Users and groups

| Command | What it does |
|---|---|
| `whoami` / `id` | Current user / UIDs and groups |
| `groups alice` | Groups a user belongs to |
| `sudo useradd -m -s /bin/bash alice` | Create a user with a home directory and shell |
| `sudo adduser alice` | Interactive version (Debian/Ubuntu) |
| `sudo passwd alice` | Set a user's password |
| `sudo usermod -aG docker alice` | Add to a group (keep `-a`, or other groups are removed) |
| `sudo gpasswd -d alice docker` | Remove from a group |
| `sudo userdel -r alice` | Delete a user and their home directory |
| `sudo groupadd devs` | Create a group |
| `sudo -i` | Root login shell |
| `sudo -u alice cmd` | Run a command as another user |
| `sudo -l` | What you are allowed to run with sudo |
| `sudo visudo` | Edit sudoers safely (checks syntax before saving) |
| `who` / `w` | Who is logged in, and what they are doing |
| `last -n 10` | Recent logins |
| `sudo chage -l alice` | Password expiry information |

Group changes apply to new login sessions. Log out and back in, or run `newgrp docker` for the current shell.

`sudo` runs one command with elevated privileges and logs it. `su` switches to another user's shell entirely. Prefer `sudo`.

[Back to top](#top)

---

<a id="network"></a>

## 14. Networking

| Command | What it does |
|---|---|
| `ip -br a` | Interfaces and addresses, one line each |
| `ip route` | Routing table and default gateway |
| `ip -br link` | Link state of each interface |
| `sudo ip link set eth0 up` | Bring an interface up |
| `nmcli device status` | NetworkManager view of devices |
| `nmcli connection show` | Saved connections |
| `resolvectl status` | DNS servers in use (systemd-resolved) |
| `ping -c 4 host` | Reachability and latency |
| `mtr host` | Continuous traceroute with loss per hop |
| `dig example.com` | DNS lookup (`+short` for just the answer) |
| `dig @1.1.1.1 example.com` | Query a specific DNS server |
| `ss -tlnp` | Listening TCP ports and the owning process |
| `ss -tunap` | All TCP/UDP sockets |
| `sudo lsof -i :8080` | What is using port 8080 |
| `nc -zv host 443` | Test whether a TCP port is open |
| `curl -I https://example.com` | Response headers only |
| `curl -fsSLO https://example.com/file` | Download, fail on HTTP errors, follow redirects |
| `wget -c https://example.com/file` | Download, resume if interrupted |
| `sudo tcpdump -i eth0 port 443` | Capture packets |

`ifconfig`, `netstat`, and `route` come from the deprecated `net-tools` package and are missing on many systems. Use `ip` and `ss` instead.

<details>
<summary>curl recipes</summary>

```bash
# JSON POST
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name": "alice"}'

# Bearer token from a variable, not typed on the command line
curl -H "Authorization: Bearer $API_TOKEN" https://api.example.com/me

# Where the time goes
curl -o /dev/null -s -w 'dns %{time_namelookup}s  connect %{time_connect}s  tls %{time_appconnect}s  total %{time_total}s\n' https://example.com

# Test a host before DNS points at it
curl --resolve example.com:443:203.0.113.10 https://example.com
```

</details>

<details>
<summary>TLS certificate checks</summary>

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
```

</details>

[Back to top](#top)

---

<a id="ssh"></a>

## 15. SSH

| Command | What it does |
|---|---|
| `ssh user@host` | Connect |
| `ssh -p 2222 user@host` | Connect on a non-standard port |
| `ssh-keygen -t ed25519 -C "laptop"` | Create a key pair |
| `ssh-copy-id user@host` | Install your public key on a server |
| `ssh-add ~/.ssh/id_ed25519` | Load a key into the agent |
| `ssh user@host 'df -h'` | Run one remote command |
| `scp file user@host:/path/` | Copy a file to a host |
| `rsync -avz --progress dir/ user@host:/path/` | Sync a directory over SSH |
| `ssh -L 8080:localhost:80 user@host` | Local forward: your port 8080 reaches the server's port 80 |
| `ssh -R 9000:localhost:3000 user@host` | Remote forward: server port 9000 reaches your port 3000 |
| `ssh -D 1080 user@host` | SOCKS proxy through the host |
| `ssh -J bastion user@internal` | Connect through a jump host |
| `ssh-keygen -R host` | Remove an old host key after a server is rebuilt |

<details>
<summary>~/.ssh/config</summary>

```
Host web
    HostName 203.0.113.10
    User deploy
    Port 2222
    IdentityFile ~/.ssh/id_ed25519

Host internal-*
    ProxyJump bastion
    User admin

Host *
    ServerAliveInterval 60
```

Then `ssh web`, `scp file web:/tmp/`, and `rsync -a dir/ web:/srv/` all use those settings.

</details>

<details>
<summary>Permissions SSH expects</summary>

SSH refuses keys that other users can read.

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519 ~/.ssh/authorized_keys ~/.ssh/config
chmod 644 ~/.ssh/id_ed25519.pub
```

</details>

<details>
<summary>Basic server hardening (/etc/ssh/sshd_config)</summary>

```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

```bash
sudo sshd -t                 # check syntax first
sudo systemctl reload ssh    # the unit is "sshd" on Fedora/RHEL/Arch
```

Keep your current session open and test a new login in a second terminal before closing it.

</details>

[Back to top](#top)

---

<a id="firewall"></a>

## 16. Firewall

| ufw (Ubuntu/Debian) | firewalld (Fedora/RHEL) | What it does |
|---|---|---|
| `sudo ufw status verbose` | `sudo firewall-cmd --list-all` | Show current rules |
| `sudo ufw allow 22/tcp` | `sudo firewall-cmd --add-service=ssh --permanent` | Allow SSH |
| `sudo ufw allow 443/tcp` | `sudo firewall-cmd --add-port=443/tcp --permanent` | Allow a port |
| `sudo ufw allow from 10.0.0.0/24 to any port 5432` | `sudo firewall-cmd --add-rich-rule='rule family=ipv4 source address=10.0.0.0/24 port port=5432 protocol=tcp accept' --permanent` | Allow from one subnet only |
| `sudo ufw delete allow 443/tcp` | `sudo firewall-cmd --remove-port=443/tcp --permanent` | Remove a rule |
| `sudo ufw enable` | `sudo firewall-cmd --reload` | Activate changes |

With firewalld, `--permanent` changes only take effect after `--reload`. Without `--permanent`, changes apply immediately but are lost at reboot.

Both tools manage nftables underneath. To see the actual ruleset: `sudo nft list ruleset`.

> **Caution:** On a remote machine, allow SSH *before* enabling the firewall, or you will lock yourself out.

[Back to top](#top)

---

<a id="archives"></a>

## 17. Archives and compression

| Command | What it does |
|---|---|
| `tar -czf out.tar.gz dir/` | Create a gzip archive |
| `tar -cJf out.tar.xz dir/` | Create an xz archive (smaller, slower) |
| `tar --zstd -cf out.tar.zst dir/` | Create a zstd archive (fast, good ratio) |
| `tar -caf out.tar.zst dir/` | Pick compression from the file extension |
| `tar -xf archive.tar.*` | Extract (compression is detected automatically) |
| `tar -xf archive.tar.gz -C /target` | Extract into a specific directory |
| `tar -tf archive.tar.gz` | List contents without extracting |
| `tar -czf out.tar.gz --exclude='*.log' dir/` | Exclude files |
| `zip -r out.zip dir/` | Create a zip archive |
| `unzip archive.zip -d target/` | Extract a zip archive |
| `unzip -l archive.zip` | List zip contents |
| `gzip file` / `gunzip file.gz` | Compress / decompress a single file |
| `zstd file` / `unzstd file.zst` | Same, with zstd |
| `zcat`, `zless`, `zgrep` | Read compressed files without extracting |

**tar flags:** `c` create, `x` extract, `t` list, `f` archive file name (followed by the name), `v` verbose, `z` gzip, `J` xz, `a` auto-detect from extension, `C` change directory.

[Back to top](#top)

---

<a id="disks"></a>

## 18. Disks and filesystems

| Command | What it does |
|---|---|
| `df -h` | Free space per filesystem |
| `df -i` | Free inodes per filesystem |
| `du -sh dir/` | Total size of a directory |
| `du -h --max-depth=1 \| sort -h` | Size of each subdirectory |
| `ncdu /` | Interactive disk usage browser |
| `lsblk -f` | Devices, partitions, filesystems, UUIDs, mount points |
| `findmnt` | Mounted filesystems as a tree |
| `sudo blkid` | UUIDs and filesystem types |
| `sudo mount /dev/sdb1 /mnt` | Mount a partition |
| `sudo umount /mnt` | Unmount |
| `sudo mount -o remount,rw /` | Remount read-write |
| `sudo mount -a` | Mount everything in `/etc/fstab` (use to test edits) |
| `sudo fdisk -l` | Partition tables |
| `sudo mkfs.ext4 /dev/sdb1` | Create a filesystem (erases the partition) |
| `sudo fsck /dev/sdb1` | Check and repair (only on unmounted filesystems) |
| `sudo smartctl -a /dev/sda` | Disk health (package `smartmontools`) |

<details>
<summary>Persistent mounts with /etc/fstab</summary>

Use UUIDs, because device names like `/dev/sdb` can change between boots.

```
# <device>                                 <mount>  <type>  <options>          <dump> <pass>
UUID=3f2a9c1e-8b4d-4e71-9a0f-6c2b1d5e7a90  /data    ext4    defaults,noatime   0      2
```

```bash
sudo blkid /dev/sdb1     # get the UUID
sudo mount -a            # test before rebooting; errors here would also break boot
```

Add `nofail` to the options for external or optional disks so a missing drive doesn't stop the boot.

</details>

<details>
<summary>Adding a swap file</summary>

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap defaults 0 0' | sudo tee -a /etc/fstab
swapon --show
```

On Btrfs, use `sudo btrfs filesystem mkswapfile --size 2G /swapfile` instead of `fallocate`.

</details>

> **Caution:** `dd`, `mkfs`, `wipefs`, and `fdisk` write directly to devices. Confirm the target with `lsblk` first. `/dev/sda` and `/dev/sdb` are one letter apart.

[Back to top](#top)

---

<a id="shell"></a>

## 19. Variables and expansion

| Syntax | What it does |
|---|---|
| `name=value` | Set a shell variable (no spaces around `=`) |
| `export NAME=value` | Set and pass to child processes |
| `echo "$NAME"` | Use a variable (quote it) |
| `unset NAME` | Remove a variable |
| `env` / `printenv` | List environment variables |
| `NAME=value cmd` | Set a variable for one command only |
| `$(cmd)` | Command substitution |
| `$((2 + 3))` | Arithmetic |
| `{a,b,c}` | Brace expansion: `cp file{,.bak}` = `cp file file.bak` |
| `{1..10}` | Sequence |
| `*`, `?`, `[abc]` | Glob patterns for filenames |
| `**` | Recursive glob (after `shopt -s globstar`) |
| `alias ll='ls -lah'` | Shortcut for a command |
| `source ~/.bashrc` | Re-read a file in the current shell |

<details>
<summary>Parameter expansion</summary>

| Expression | Result for `f=archive.tar.gz` |
|---|---|
| `${f}` | `archive.tar.gz` |
| `${#f}` | `14` (length) |
| `${f%.gz}` | `archive.tar` (remove shortest suffix) |
| `${f%%.*}` | `archive` (remove longest suffix) |
| `${f#*.}` | `tar.gz` (remove shortest prefix) |
| `${f/tar/zip}` | `archive.zip.gz` (replace first) |
| `${f^^}` | `ARCHIVE.TAR.GZ` (uppercase) |
| `${missing:-default}` | `default` if unset or empty |
| `${missing:?error text}` | Exit with an error if unset or empty |

</details>

<details>
<summary>Quoting rules</summary>

```bash
name="Alice Smith"
echo "$name"     # Alice Smith: variables expand inside double quotes
echo '$name'     # $name: nothing expands inside single quotes
touch $name      # creates two files, "Alice" and "Smith"
touch "$name"    # creates one file, "Alice Smith"
```

Quote every variable unless you specifically want word splitting.

</details>

<details>
<summary>Useful variables and shell config files</summary>

| Variable | Meaning |
|---|---|
| `$HOME`, `$USER`, `$PWD` | Home directory, username, current directory |
| `$PATH` | Directories searched for commands, separated by `:` |
| `$EDITOR` | Editor used by `crontab -e`, `git commit`, and others |
| `$?` | Exit status of the last command (0 = success) |
| `$$` | PID of the current shell |
| `$!` | PID of the last background job |
| `$0`, `$1`, `$@`, `$#` | Script name, first argument, all arguments, argument count |

| File | Read when |
|---|---|
| `~/.bashrc` | Every interactive non-login shell (most terminal windows) |
| `~/.bash_profile` or `~/.profile` | Login shells (SSH, console login) |
| `/etc/environment` | System-wide variables, at login |

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

</details>

[Back to top](#top)

---

<a id="redirection"></a>

## 20. Redirection and pipes

| Syntax | What it does |
|---|---|
| `cmd > file` | Write stdout to a file (overwrite) |
| `cmd >> file` | Append stdout to a file |
| `cmd 2> file` | Write stderr to a file |
| `cmd > file 2>&1` | Write stdout and stderr to the same file |
| `cmd &> file` | Same, Bash shorthand |
| `cmd > /dev/null 2>&1` | Discard all output |
| `cmd < file` | Read stdin from a file |
| `cmd1 \| cmd2` | Pipe stdout of `cmd1` into `cmd2` |
| `cmd1 \|& cmd2` | Pipe stdout and stderr |
| `cmd \| tee file` | Show output and save it |
| `cmd \| sudo tee file > /dev/null` | Write to a root-owned file |
| `cmd1 && cmd2` | Run `cmd2` only if `cmd1` succeeded |
| `cmd1 \|\| cmd2` | Run `cmd2` only if `cmd1` failed |
| `cmd1 ; cmd2` | Run both regardless |
| `diff <(cmd1) <(cmd2)` | Process substitution: treat output as a file |

<details>
<summary>Notes</summary>

**Order matters.** `cmd > file 2>&1` sends both streams to the file. `cmd 2>&1 > file` sends stderr to the terminal, because it was copied before stdout was redirected.

**Why `sudo echo x > /etc/file` fails.** The redirection is done by your own shell, not by sudo. Use `tee`:

```bash
echo "vm.swappiness=10" | sudo tee /etc/sysctl.d/99-swap.conf
```

**Here-documents**

```bash
cat > config.ini <<'EOF'
[server]
port = 8080
EOF
```

Quoting `'EOF'` keeps `$variables` from being expanded inside the block.

</details>

[Back to top](#top)

---

<a id="scripting"></a>

## 21. Scripting essentials

```bash
#!/usr/bin/env bash
set -euo pipefail    # stop on errors, unset variables, and failures inside pipes

readonly BACKUP_DIR="/var/backups/app"
log() { printf '%s %s\n' "$(date '+%F %T')" "$*"; }
trap 'log "finished with exit code $?"' EXIT   # runs however the script ends

if [[ $# -lt 1 ]]; then
  echo "Usage: $0 <source-dir>" >&2
  exit 1
fi

src="$1"
mkdir -p "$BACKUP_DIR"

for f in "$src"/*.conf; do
  [[ -e "$f" ]] || continue          # no matches
  cp -- "$f" "$BACKUP_DIR/"
  log "copied $f"
done
```

<details>
<summary>Tests</summary>

| Test | True when |
|---|---|
| `[[ -e path ]]` | Path exists |
| `[[ -f path ]]` / `[[ -d path ]]` | Regular file / directory |
| `[[ -r path ]]`, `-w`, `-x` | Readable, writable, executable |
| `[[ -s path ]]` | File exists and is not empty |
| `[[ -z "$s" ]]` / `[[ -n "$s" ]]` | String is empty / not empty |
| `[[ "$a" == "$b" ]]` | Strings equal |
| `[[ "$s" == *.log ]]` | Glob match |
| `[[ "$s" =~ ^[0-9]+$ ]]` | Regex match |
| `(( n > 5 ))` | Arithmetic comparison |
| `[[ $n -eq 5 ]]`, `-ne`, `-lt`, `-le`, `-gt`, `-ge` | Numeric comparison |

</details>

<details>
<summary>Loops and control flow</summary>

```bash
for i in {1..5}; do echo "$i"; done

while IFS= read -r line; do
  echo "line: $line"
done < input.txt

case "$1" in
  start) echo "starting" ;;
  stop)  echo "stopping" ;;
  *)     echo "usage: $0 start|stop"; exit 1 ;;
esac

if command -v docker >/dev/null; then
  echo "docker is installed"
fi
```

</details>

**Check scripts with [ShellCheck](https://www.shellcheck.net)** (`shellcheck script.sh`). It catches most quoting mistakes and common pitfalls.

[Back to top](#top)

---

<a id="tmux"></a>

## 22. tmux

tmux keeps terminal sessions running on a server after you disconnect, and splits one terminal into panes.

| Command | What it does |
|---|---|
| `tmux new -s work` | Start a named session |
| `tmux ls` | List sessions |
| `tmux attach -t work` | Reattach |
| `tmux kill-session -t work` | End a session |

Inside tmux, press the prefix `Ctrl+B`, release, then the key:

| Key | Action |
|---|---|
| `d` | Detach (session keeps running) |
| `c` | New window |
| `n` / `p` / `0`-`9` | Next / previous / numbered window |
| `,` | Rename window |
| `%` / `"` | Split vertically / horizontally |
| Arrow keys | Move between panes |
| `z` | Zoom the current pane in and out |
| `x` | Close the current pane |
| `[` | Scroll mode (`q` to exit) |
| `s` | Pick a session from a list |

[Back to top](#top)

---

<a id="shortcuts"></a>

## 23. Keyboard shortcuts (Bash / readline)

| Keys | Action |
|---|---|
| `Ctrl+C` | Interrupt the running command |
| `Ctrl+Z` | Suspend the running command |
| `Ctrl+D` | End of input; exits the shell on an empty line |
| `Ctrl+L` | Clear the screen |
| `Ctrl+R` | Search history backward (press again for older matches) |
| `Ctrl+A` / `Ctrl+E` | Start / end of line |
| `Alt+B` / `Alt+F` | Back / forward one word |
| `Ctrl+W` | Delete the word before the cursor |
| `Ctrl+U` / `Ctrl+K` | Delete to start / end of line |
| `Ctrl+Y` | Paste the last deleted text |
| `Alt+.` | Insert the last argument of the previous command |
| `Ctrl+X Ctrl+E` | Edit the current command in `$EDITOR` |
| `Tab` / `Tab Tab` | Complete / show all completions |
| `!!` | Previous command (`sudo !!` reruns it with sudo) |
| `!$` | Last argument of the previous command |
| `^old^new` | Rerun the previous command with a substitution |

If the terminal freezes, you may have pressed `Ctrl+S` (pause output). `Ctrl+Q` resumes it.

[Back to top](#top)

---

<a id="oneliners"></a>

## 24. One-liners

```bash
# Largest files under the current directory
find . -type f -printf '%s\t%p\n' 2>/dev/null | sort -rn | head -10 | numfmt --field=1 --to=iec

# Largest directories, one level deep
du -h --max-depth=1 2>/dev/null | sort -rh | head -10

# Which process is listening on a port
sudo ss -tlnp 'sport = :8080'

# Rename *.txt to *.md
for f in *.txt; do mv -- "$f" "${f%.txt}.md"; done

# Delete files older than 30 days (run without -delete first)
find /var/tmp/app -type f -mtime +30 -delete

# Timestamped backup of a config file
cp /etc/nginx/nginx.conf{,.$(date +%F)}

# Search code for TODOs, with line numbers
grep -rn --include='*.py' 'TODO' .

# Top 10 commands you use
history | awk '{print $2}' | sort | uniq -c | sort -rn | head

# Random password
openssl rand -base64 24

# Serve the current directory over HTTP on port 8000
python3 -m http.server 8000

# Public IP address
curl -s https://ifconfig.me

# Watch a directory's size
watch -n 5 du -sh /var/log

# Compare a file on two servers
diff <(ssh web1 cat /etc/hosts) <(ssh web2 cat /etc/hosts)

# Remove stopped containers, unused networks, dangling images, and build cache
docker system prune
```

[Back to top](#top)

---

<a id="troubleshooting"></a>

## 25. Troubleshooting

| Symptom | Check | Likely cause / fix |
|---|---|---|
| Disk full | `df -h`, then `du -h --max-depth=1 / 2>/dev/null \| sort -h` | Logs, caches, old kernels, container images |
| Disk full, but `du` shows less | `sudo lsof +L1` | Deleted files still held open. Restart the process holding them. |
| "No space left" with free space | `df -i` | Out of inodes (many small files) |
| "Read-only file system" | `sudo dmesg -T \| tail`, `findmnt /` | Filesystem errors forced a remount. Check the disk, run `fsck`. |
| Port already in use | `sudo ss -tlnp 'sport = :PORT'` | Another process or an old instance is still running |
| Process won't stop | `ps -o pid,stat,cmd -p PID` | Try `kill`, then `kill -9`. State `D` means stuck in I/O; even `-9` waits. |
| Process was killed unexpectedly | `journalctl -k \| grep -i -e oom -e killed` | Out of memory. Add RAM or swap, or limit the process. |
| "Permission denied" running a script | `ls -l script.sh` | Missing execute bit: `chmod +x`. Or the filesystem is mounted `noexec`. |
| "Permission denied" on a file | `ls -l file`, `namei -l /full/path` | A parent directory is missing `x` for your user |
| "command not found" | `type cmd`, `echo "$PATH"` | Not installed, or not in `PATH` |
| `bad interpreter: ^M` | `file script.sh` | Windows line endings: `sed -i 's/\r$//' script.sh` |
| Service won't start | `systemctl status svc`, `journalctl -u svc -b` | Bad config, wrong path, permissions, port conflict |
| Name resolution fails | `resolvectl status`, `dig example.com` | DNS server unreachable or misconfigured |
| No network | `ip -br a`, `ip route`, `ping -c 3 1.1.1.1` | Interface down, no address, or no default route |
| SSH key rejected | `ssh -v user@host` | Wrong key, or permissions on `~/.ssh` are too open |
| "Host key verification failed" | `ssh-keygen -R host` | Server was reinstalled. Verify the new fingerprint before accepting. |
| "Too many open files" | `ulimit -n`, `ls /proc/PID/fd \| wc -l` | Raise `LimitNOFILE=` in the service unit, or fix a file handle leak |
| System is slow | `uptime`, `vmstat 1`, `iostat -xz 1` | CPU-bound, swapping, or waiting on disk |

[Back to top](#top)

