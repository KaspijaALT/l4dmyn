# ICS0021 Exam Prep: Practice Tasks, Commands and Explanations

Built from the course repo (Homework.md and Practice.md, weeks 2-15). The VM in the homework is Rocky Linux 9 (dnf, firewalld, SELinux, chronyd), so the commands below are RHEL-style. Replace UNI\_ID, usernames and paths with whatever your exam task gives you.

## START HERE: the fastest points (10-point plan)

No exam is passed by understanding everything. It is passed by banking the short, mechanical tasks first. Below are the tasks most likely to appear, ordered from cheapest to most expensive, with the few commands that solve each. Learn this section first, then the detailed sections after it.

**How to run the exam**

1. Read all tasks first (5-10 min). Mark each one EASY / MEDIUM / HARD.
2. Do every EASY task first. Never spend more than 8 minutes on one task; skip it and come back.
3. After any change, run the check command. The grader tests the final state, so a task is done only when the check works.
4. Use `sudo` for anything that touches the system. In every man page, press `/` then a keyword to search.
5. Skip these unless you have spare time: SELinux policy module, building an RPM, the panic-mode script, LUKS.

**Bank 1: users, groups, sudo (about 2 min each)**

```bash
sudo groupadd GROUP                      # new group
sudo useradd -m -G GROUP USER            # new user with home dir, in a group
sudo usermod -aG GROUP USER              # add to a group (keep the -a)
sudo passwd USER                         # set password
sudo usermod -L USER                     # lock account
sudo usermod -s /sbin/nologin USER       # no login shell
sudo chage -M 60 USER                    # password expires after 60 days
sudo userdel -r USER                     # delete user + home
sudo visudo -f /etc/sudoers.d/GROUP      # then add:  %GROUP ALL=(ALL) NOPASSWD: ALL
id USER ; getent passwd USER ; sudo -l -U USER      # checks
```

**Bank 2: file permissions, ownership, ACLs (2 min each)**

```bash
sudo chown USER:GROUP FILE               # owner and group
sudo chmod 640 FILE                      # owner rw, group r, others nothing
sudo chmod g+s DIR                       # new files inherit the directory's group
sudo setfacl -m u:USER:rw FILE           # give one user rw
sudo setfacl -m u:USER:--- FILE          # explicitly deny one user
sudo setfacl -x u:USER FILE              # remove an entry
getfacl FILE ; ls -l FILE                # checks
```

Octal cheat: r=4 w=2 x=1, digits are owner, group, others. 7=rwx 6=rw- 5=r-x 4=r-- 0=nothing.

**Bank 3: find (3 min each; read the condition word by word)**

```bash
find /DIR -maxdepth 1 -type d -name '*TEXT*'         # directly under /DIR only
find /usr -path /usr/local -prune -o -type f -size +1048575c -print   # >= 1 MiB, skip /usr/local
find /usr -path /usr/local -prune -o -type f ! -perm -u=r -print     # owner cannot read
find /DIR -type f -user USER                          # by owner
find /DIR -type f -perm /111                          # any execute bit
find /DIR -type f -nogroup -o -type f -nouser         # numeric owner/group with no name
find /DIR -type f -mtime -2                           # changed in the last 2 days
```

**Bank 4: cron and systemd (2-3 min each)**

```bash
crontab -e          # edit your crontab; crontab -l to list
# fields: minute hour day-of-month month day-of-week command
# 0 8 * * *  every day 08:00 | */15 * * * * every 15 min | 0 9 * * 1-5 weekdays 09:00
# 30 7 1,15 * * on the 1st and 15th at 07:30

systemctl status NAME                    # why is it failing?
journalctl -u NAME -b -n 50              # last 50 log lines of that service
systemctl cat NAME                       # read the unit file (wrong path? wrong user?)
sudo systemctl daemon-reload             # after editing a unit file
sudo systemctl enable --now NAME         # start now AND at boot
sudo systemctl restart NAME
```

Broken-service routine: `status`, then `journalctl -u`, then `cat`, fix the file, `daemon-reload`, `restart`, `status`.

**Bank 5: processes (2 min each)**

```bash
ps aux --sort=-%mem | head              # biggest memory users
ps -o pid,ppid,ni,stat,cmd -p PID       # details of one process
kill PID ; kill -9 PID                  # polite stop ; force kill
kill -STOP PID ; kill -CONT PID         # pause ; resume
sleep 3h &                              # run in background, then:  echo $!  gives the PID
nice -n 10 sleep 7h &  ;  renice -n 15 -p PID
readlink /proc/PID/cwd ; readlink /proc/PID/exe ; ls -l /proc/PID/fd
```

**Bank 6: time, logging (3 min each)**

```bash
# NTP: put this line in /etc/chrony.conf    pool 0.pool.ntp.org iburst
sudo systemctl enable --now chronyd ; chronyc sources ; chronyc tracking

logger -p local0.err 'test message'                    # write a log line
journalctl -p err -b                                   # errors since boot
journalctl -u sshd | grep -i failed                    # failed SSH logins
sudo journalctl -u sshd | grep -oE 'from [0-9.]+' | sort | uniq -c   # counts per IP
```

Logrotate file (/etc/logrotate.d/NAME):

```
/var/log/NAME/NAME.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
}
```

Check it with `sudo logrotate -d /etc/logrotate.d/NAME`. Route a facility to a file with rsyslog: a file in /etc/rsyslog.d/ containing `local0.*  /var/log/x.log`, then `sudo rsyslogd -N1 && sudo systemctl restart rsyslog`.

**Bank 7: firewall, SSH, archives (3-5 min each)**

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp ; sudo firewall-cmd --reload
sudo firewall-cmd --permanent --add-service=http ; sudo firewall-cmd --reload
sudo firewall-cmd --list-all                          # check
sudo firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=1.2.3.4 port port=4242 protocol=tcp drop'     # silent block
sudo firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=1.2.3.0/24 port port=4242 protocol=tcp reject'  # explicit block
sudo firewall-cmd --permanent --add-forward-port=port=80:proto=tcp:toport=8080     # port translation

sudo vi /etc/ssh/sshd_config.d/50-hardening.conf      # PermitRootLogin no / PasswordAuthentication no
sudo sshd -t && sudo systemctl reload sshd            # validate, then apply (keep a 2nd session open)

tar -cf out.tar DIR ; tar -czf out.tar.gz DIR ; tar -tf out.tar | head ; tar -xf out.tar
rsync -a FILE user@host:/path/
ss -tlnp                                              # who listens on which port
```

**Bank 8: packages (3 min each)**

```bash
rpm -qf $(which CMD)                    # which package owns this file
rpm -V PKG                              # what is damaged in that package
sudo dnf reinstall PKG                  # repair it
sudo dnf install ./file.rpm             # install a local rpm and its dependencies
dnf history ; sudo dnf history undo N   # undo one transaction
dnf provides '*/bin/CMD'                # which package gives this command
```

**Bank 9: storage and boot (5-10 min each; do the LVM one slowly)**

```bash
lsblk -f                                                          # look first, never touch /dev/vda
sudo parted -s /dev/vdb mklabel gpt
sudo parted -s /dev/vdb mkpart p1 1MiB 6657MiB
sudo parted -s /dev/vdb mkpart p2 6657MiB 8193MiB
sudo pvcreate /dev/vdb1 ; sudo vgcreate vg1 /dev/vdb1 ; sudo lvcreate -L 5G -n lv1 vg1
sudo mkfs.ext4 /dev/vg1/lv1 ; sudo mkdir -p /mnt/MOUNTPOINT
sudo mkswap /dev/vdb2 ; sudo swapon /dev/vdb2
sudo blkid /dev/vg1/lv1 /dev/vdb2                                 # copy UUIDs into /etc/fstab
#   UUID=...  /mnt/MOUNTPOINT  ext4  defaults  0 2
#   UUID=...  none             swap  defaults  0 0
sudo mount -a ; swapon --show ; df -h /mnt/MOUNTPOINT             # test BEFORE rebooting

sudo grubby --update-kernel ALL --args=ipv6.disable=1 ; sudo reboot   # kernel argument
cat /proc/cmdline                                                      # check after reboot
```

**Bank 10: web and containers (5 min each)**

```bash
sudo dnf install -y nginx ; sudo systemctl enable --now nginx
sudo nginx -t                                           # always test the config
sudo firewall-cmd --permanent --add-service=http ; sudo firewall-cmd --reload
podman pull IMAGE ; podman run -d --name app -p 127.0.0.1:3000:3000 IMAGE
podman ps -a ; podman logs app ; podman stop app ; podman rm app
```

**Scripting skeleton (the most likely script task)**

```bash
#!/bin/bash
if [[ $# -ne 2 ]]; then echo 'Usage: script FILE DIR' >&2; exit 1; fi
while read -r a b; do
    [[ -e $2/$a ]] && chmod "$b" "$2/$a" || echo "Missing: $a" >&2
done < "$1"
exit 0
```

Then `chmod +x script.sh`. A full, safer version is in section C1.

**Universal rescue moves when you are stuck**

- Error message: read it, copy the key words into your allowed search engine, and add the tool name (for example `firewall-cmd rich rule priority`).
- Unknown command: `man -k keyword` or `apropos keyword`.
- Unit or service problem: `systemctl status NAME`, then `journalctl -xeu NAME`.
- Config problem: most services have a test command: `sshd -t`, `nginx -t`, `rsyslogd -N1`, `logrotate -d`, `visudo -c`, `mount -a`, `systemd-analyze verify`.
- Permission denied: `ls -l`, `getfacl`, `ls -Z` (SELinux label), `id`.
- Locked yourself out of a change: that is why you keep a second SSH session open and test before reloading.

**Read this first**

- I wrote these from the task descriptions and have not run them on your VM. Always verify with the check command listed under each task.
- The exam is graded on functionality, so any working method is fine. Understand why each command works, because the exam adds twists to the homework tasks.
- Triage: read all 42 tasks first, do the 2-minute ones first, and do not sink an hour into one task.
- Before touching anything risky (sshd, firewall, fstab, SELinux), make the change temporary or test it from a second session.
- Your best exam resources are man pages. Know where to look: `man 5 sudoers`, `man find`, `man setfacl`, `man 5 crontab`, `man 5 anacrontab`, `man 5 logrotate.conf` (or `man logrotate`), `man 5 firewalld.richlanguage`, `man 5 fstab`, `man ps`, `man 7 signal`, `man proc`. Use `man -k keyword` or `apropos keyword` to search, and `/pattern` inside a man page.

## A. Users and access control (week 3)

### A1. Find and remove a suspicious account

Investigate before changing anything. Things that look suspicious: UID 0 on a non-root account, a login shell on a service-style account, an odd home directory, recent logins, an SSH key in the home directory, a sudoers entry.

```bash
getent passwd | awk -F: '$3>=1000'          # regular users
awk -F: '$3==0' /etc/passwd                 # anyone with UID 0 besides root?
awk -F: '$7 !~ /(nologin|false)$/' /etc/passwd   # accounts with a real login shell
ls -la /home                                # odd home dirs
sudo ls -la /home/SUSPECT /home/SUSPECT/.ssh
last | head; sudo lastb | head; lastlog | grep -v Never
sudo passwd -S SUSPECT ; sudo chage -l SUSPECT
sudo grep -rn SUSPECT /etc/sudoers /etc/sudoers.d/
id SUSPECT ; getent group SUSPECT
```

Remove the account, its home directory and its private group, then verify:

```bash
sudo pkill -u SUSPECT                       # kill its processes first
sudo userdel -r SUSPECT                     # -r removes home and mail spool
getent group SUSPECT && sudo groupdel SUSPECT   # only if the private group remains

getent passwd SUSPECT; getent group SUSPECT; ls -d /home/SUSPECT; id SUSPECT
```

All four verification commands should print nothing or an error. `userdel -r` normally removes the user's private group too (a group with the same name that is the user's primary group and has no other members). Check anyway.

Files: /etc/passwd is `name:x:UID:GID:comment:home:shell`, /etc/shadow holds password hashes and aging, /etc/group is `name:x:GID:members`.

### A2. Other user and sudo tasks that are likely

```bash
sudo groupadd operators
sudo useradd -m -G operators operator1      # -m home dir, -G supplementary groups
sudo usermod -aG operators bob              # ALWAYS -a with -G, or you wipe other groups
sudo passwd operator1
sudo chage -M 90 -W 7 operator1             # max age 90 days, warn 7
sudo usermod -s /sbin/nologin svc ; sudo usermod -L bob   # change shell / lock
id operator1 ; groups operator1
```

Sudo: always edit with `visudo`, or put a file in /etc/sudoers.d/ using `visudo -f /etc/sudoers.d/operators`.

```sudoers
%operators ALL=(ALL) NOPASSWD: ALL
%operators ALL=(ALL) PASSWD: /usr/bin/systemctl restart httpd
```

Check with `sudo -l -U operator1`. When several rules match, privileges accumulate and the tag (PASSWD/NOPASSWD) from the last matching rule wins. Files in sudoers.d are read in lexical order. Use `su - user` (with the dash) to get the target's full environment.

## B. Permissions, ACLs and find (week 4)

### B1. Find five suspicious paths (homework-find)

Each find expression is one line. Search roots and what each flag means:

```bash
# 1. executable in a memory-backed fs (tmpfs: /dev/shm, often /tmp), group id with no name
find /dev/shm /tmp /run -type f -perm /111 -nogroup 2>/dev/null
# 2. directory directly under /etc with your ID in the name
find /etc -maxdepth 1 -type d -name '*UNI_ID*'
# 3. file under /usr (not /usr/local) that its owner cannot read
find /usr -path /usr/local -prune -o -type f ! -perm -u=r -print
# 4. directly under /var: starts with 3 digits, contains ID, 5-letter extension
find /var -maxdepth 1 -type f -name '[0-9][0-9][0-9]*UNI_ID*.[a-z][a-z][a-z][a-z][a-z]'
# 5. file under /usr (not /usr/local) of at least 1 MiB
find /usr -path /usr/local -prune -o -type f -size +1048575c -print
```

Notes: `-perm -u=r` means all listed bits are set, so `! -perm -u=r` means the owner has no read bit. `-perm /111` means any execute bit is set. `-nogroup` and `-nouser` match IDs that have no name. `-size +1048575c` (bytes, no rounding) means at least 1 MiB, because `-size 1M` rounds up and is a trap. `-prune` needs `-o ... -print`. To find tmpfs mounts: `findmnt -t tmpfs`. Other filters: `-user`, `-group`, `-mtime -2`, `-newer FILE`, `-type l`, `-perm -4000` (setuid).

### B2. Ownership and permissions

```bash
sudo chown hwuser1:hwgroup1 /home/UNI_ID/file1 ; sudo chmod 640 /home/UNI_ID/file1
sudo chown hwuser2:hwgroup2 /home/UNI_ID/file2 ; sudo chmod 570 /home/UNI_ID/file2
sudo chown hwuser3:hwgroup3 /home/UNI_ID/file3 ; sudo chmod 777 /home/UNI_ID/file3
ls -l /home/UNI_ID/file?
```

Octal: r=4, w=2, x=1, in the order owner-group-other. file1: owner rw (6), group r (4), other nothing (0) gives 640. file2: owner r-x (5), group rwx (7), other 0 gives 570. Symbolic form works too: `chmod u=rw,g=r,o= file1`. Setuid is 4000, setgid 2000, sticky 1000.

### B3. ACLs

```bash
sudo setfacl -m u:hwuser1:r,u:hwuser2:r,u:hwuser3:--- /home/UNI_ID/acl-file1
sudo setfacl -m u:hwuser1:rw,u:hwuser3:rw,u:hwuser2:r /home/UNI_ID/acl-file2
sudo setfacl -m u:hwuser1:r,u:hwuser2:rx,u:hwuser3:rx /home/UNI_ID/acl-file3
getfacl /home/UNI_ID/acl-file1
```

`-m` modifies, `-x u:name` removes one entry, `-b` removes all, `-d` sets a default ACL on a directory (inherited by new files), `-R` recurses. A `+` after the mode in `ls -l` means an ACL exists. The mask entry caps the effective permissions of named users and groups, so check getfacl for `#effective:`.

### B4. umask, setgid and shared directories (class lab)

```bash
sudo groupadd operators ; sudo useradd -m -G operators operator1
sudo -iu operator1                    # login shell
umask                                # 0022 default
mkdir /tmp/shared ; touch /tmp/shared/initial.txt ; ls -ld /tmp/shared ; ls -l /tmp/shared
sudo chgrp operators /tmp/shared      # new files still get the creator's group
sudo chmod g+s /tmp/shared            # setgid: new files inherit group operators
umask 027 ; touch /tmp/shared/restricted.txt ; ls -l /tmp/shared/restricted.txt   # -rw-r-----
echo 'umask 007' >> /home/operator1/.bashrc     # persistent; test with a fresh login shell
```

Files are created with mode 666 and directories with 777, minus the umask. So 027 gives 640 for files.

## C. Scripting and automation (week 5)

### C1. The permissions script (homework-permissions.sh)

```bash
#!/bin/bash
if [[ $# -ne 2 ]]; then
    echo "Usage: $0 PERMISSIONS_FILE DIRECTORY" >&2
    exit 1
fi
perm_file=$1
dir=$2
[[ -f $perm_file ]] || { echo "Error: $perm_file not found" >&2; exit 1; }
[[ -d $dir ]] || { echo "Error: $dir not found" >&2; exit 1; }

while read -r name mode _ || [[ -n $name ]]; do
    [[ -z $name || $name == \#* ]] && continue
    if [[ -e $dir/$name ]]; then
        chmod "$mode" "$dir/$name"
    else
        echo "Missing file: $name" >&2
    fi
done < "$perm_file"
exit 0
```

Then `chmod +x script.sh`, run `shellcheck script.sh` and `bash -n script.sh`. Requirements covered: exact two arguments (exit non-zero otherwise), missing file reported by name and processing continues, success exit code at the end. `$#` is the argument count, `$0` the script name, `$@` all arguments, `$?` the last exit status.

Useful extras from the lectures: `set -euo pipefail`, `trap cleanup EXIT`, `getopts`, `shopt -s nullglob`, `source file`, `mktemp`.

### C2. Crontab lines (minute hour day-of-month month day-of-week)

```cron
0 8 * * *            # every day 08:00
30 18 * * 1          # every Monday 18:30
*/15 * * * *         # every 15 minutes
10 * * * *           # minute 10 of every hour
0 0 1 * *            # first of every month, midnight
45 23 * * 5,6        # Friday and Saturday 23:45
0 9 * * 1-5          # weekdays 09:00
*/5 9-17 * * *       # every 5 min during hours 9 to 17
0 12 * 6-8 *         # noon every day in Jun-Aug
30 7 1,15 * *        # 1st and 15th at 07:30
*/20 8-12 * * 1-5    # every 20 min, hours 8-12, weekdays
10 5 * 1,2 0         # Sundays in Jan and Feb at 05:10
* 3 * * *            # every minute during the 03:00 hour
5 0 1-31/3 * *       # 00:05 on days 1,4,7,...
*/7 9,13,17 * * 1,3,5   # every 7 min in hours 9,13,17 on Mon, Wed, Fri
```

Edit with `crontab -e`, list with `crontab -l`. System crontabs in /etc/cron.d/ have an extra user column before the command.

### C3. Anacron entry

Anacron runs missed jobs after downtime. Format of /etc/anacrontab: `period-in-days  delay-in-minutes  job-identifier  command`.

```
1   5   ics0021-perms   /home/UNI_ID/ics0021/05/homework-permissions.sh /home/UNI_ID/ics0021/05/sample.txt /home/UNI_ID/ics0021/05/files
```

Period 1 means daily, the delay is any number of minutes, and the identifier must be unique. Check the timestamp files with `ls /var/spool/anacron`.

## D. System maintenance and monitoring (weeks 6, 7)

### D1. Processes, jobs, signals and nice values

```bash
sleep 600                  # Ctrl+Z to suspend
jobs ; bg %1 ; fg %1       # Ctrl+C to terminate
sleep 600 &  ;  echo $!    # background, record the PID
ps -o pid,ppid,ni,stat,cmd -p PID ; ps --forest -u $USER ; pstree -p ; top -p PID
kill -STOP PID ; ps -o stat -p PID     # state T = stopped
kill -CONT PID
kill -TERM PID ; ps -p PID             # gone
sleep 6h & kill -STOP $!               # leave it stopped
nice -n 10 sleep 7h &
renice -n 15 -p $!                     # leave it running
```

SIGTERM (15) is a polite request that can be caught, SIGKILL (9) cannot be caught, SIGSTOP pauses and cannot be caught, SIGCONT resumes. Prefer signal names (`man 7 signal`). Process states from `ps`: R running, S sleeping, D uninterruptible (usually I/O), T stopped, Z zombie. `pkill -f pattern` and `killall name` signal by name.

### D2. Process investigation (week 6 homework)

```bash
PID=$(systemctl show -p MainPID --value process-lab.service)
ps -o pid,stat,ni,%cpu,rss,etime,cmd -p $PID      # state and why: S = sleeping, waiting for an event
grep -E 'State|VmRSS|Threads' /proc/$PID/status
ls -l /proc/$PID/fd                               # 0 stdin, 1 stdout, 2 stderr, plus files and sockets
readlink /proc/$PID/cwd                           # current working directory
readlink /proc/$PID/exe                           # path of the ELF executable
sudo cat /proc/$PID/io                            # rchar, wchar, read_bytes, write_bytes ...
grep VmRSS /proc/$PID/status; sleep 10; grep VmRSS /proc/$PID/status   # two samples
```

For the report, give each answer with the command and its output. File descriptors: 0/1/2 are stdin/stdout/stderr, and anything else in `ls -l /proc/PID/fd` shows an open file or socket and what it is for. `read_bytes` is bytes the process actually caused to be fetched from storage. `rchar` counts all bytes passed to read syscalls, including cached ones.

### D3. systemd services and timers

```bash
systemctl status UNIT ; systemctl is-active UNIT ; systemctl is-enabled UNIT
sudo systemctl enable --now UNIT ; sudo systemctl restart UNIT ; sudo systemctl mask UNIT
systemctl cat UNIT ; sudo systemctl edit UNIT        # drop-in override
sudo systemctl daemon-reload                         # after creating or editing unit files
journalctl -u UNIT -b -p warning ; journalctl -xeu UNIT
```

Troubleshooting a broken service (week7-greeter.service style): `systemctl status`, then `journalctl -u NAME`, then `systemctl cat NAME`. Typical causes are a wrong ExecStart path, a script that is not executable, a missing file, a wrong User=, or an SELinux denial. Fix it, `daemon-reload`, `restart`, and check `status`.

Timer: the .timer defines when and the same-named .service defines what. Example timer: `[Timer] OnCalendar=minutely`, `AccuracySec=1s`, `[Install] WantedBy=timers.target`. Enable the timer, not the service: `systemctl enable --now x.timer`, and see all of them with `systemctl list-timers`.

### D4. NTP with chrony

Edit /etc/chrony.conf: comment out other `pool` or `server` lines and add `pool 0.pool.ntp.org iburst`.

```bash
sudo systemctl enable --now chronyd
sudo systemctl restart chronyd
chronyc sources -v ; chronyc tracking ; timedatectl     # want: System clock synchronized: yes
sudo chronyc makestep                                   # step the clock now if far off
```

If it cannot sync, check the firewall (UDP 123 out), DNS resolution, and `systemctl status chronyd`.

### D5. Logging: logger, journalctl, rsyslog, log rotation

```bash
logger -p local0.err -t mytag 'hello'
journalctl --since '5 minutes ago' ; journalctl -p err ; journalctl -t mytag ; journalctl -u sshd
journalctl _COMM=sshd | grep -i 'failed'
sudo journalctl -u sshd | grep -oE 'from [0-9.]+' | sort | uniq -c    # failed login sources
```

Route a facility to a file: /etc/rsyslog.d/10-x.conf containing `local0.*  /var/log/x.log`. Validate with `sudo rsyslogd -N1`, then `sudo systemctl restart rsyslog`.

Ship logs to a remote server over TCP: /etc/rsyslog.d/20-ship.conf containing `authpriv.info  @@ics0021-logs:601`. One @ means UDP and two @@ means TCP. `authpriv.info` matches info and every higher severity. Test: `logger -p authpriv.err 'ship test'`.

Persistent journal: create /etc/systemd/journald.conf.d/10-persistent.conf with `[Journal]` and `Storage=persistent`, then `sudo mkdir -p /var/log/journal`, `sudo systemd-tmpfiles --create --prefix /var/log/journal`, `sudo systemctl restart systemd-journald`. Verify after reboot with `journalctl --list-boots`.

Logrotate task (/etc/logrotate.d/firewalld):

```
/var/log/firewalld/firewalld.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
    mail admin@example.com
    mailfirst
}
```

`missingok` tolerates a missing log, `notifempty` skips empty logs, and `mail` with `mailfirst` mails the just-rotated file (the default `maillast` mails the one about to be deleted). Create the directory with `sudo mkdir -p /var/log/firewalld`. Validate with `sudo logrotate -d /etc/logrotate.d/firewalld` (dry run, shows errors).

## E. Networking and data transfer (weeks 8, 9, 10)

### E1. Networking

```bash
ip -br a ; ip r ; ip r get 8.8.8.8 ; nmcli dev show ; nmcli con show
ss -tlnp                       # listening TCP sockets with process names
nc -l 5000                     # server;  on the other machine: nc SERVER_IP 5000
cat /etc/hosts /etc/resolv.conf ; hostnamectl ; dig example.com
sudo nmcli con mod NAME ipv4.addresses 192.168.42.50/24 ipv4.method manual ; sudo nmcli con up NAME
```

A wrong subnet mask breaks routing because the kernel decides what is on-link from address plus mask, so the machine ARPs for hosts that are not actually local, or sends local traffic to the gateway. A connection (profile) in NetworkManager is the rule-set applied to a device.

### E2. Hardening SSH

Put your changes in a drop-in, for example /etc/ssh/sshd\_config.d/50-hardening.conf:

```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
X11Forwarding no
```

Always `sudo sshd -t` (validates syntax) before `sudo systemctl reload sshd`, and test with a second session that stays open. Make sure your public key is already in \~/.ssh/authorized\_keys (mode 600, directory 700) before disabling passwords.

Client config (\~/.ssh/config):

```
Host myvm
    HostName 10.0.0.5
    User UNI_ID
    Port 22
    IdentityFile ~/.ssh/id_ed25519
    PreferredAuthentications publickey
    HostKeyAlgorithms ssh-ed25519
    ProxyJump jumphost
```

Forwarding: `ssh -L 8080:internal-web:80 server` (local listener to a fixed destination), `ssh -R 8080:localhost:3000 server` (listener on the server comes back to you), `ssh -D 1080 server` (SOCKS proxy). Keys: `ssh-keygen -t ed25519` and `ssh-copy-id user@host`.

### E3. Archives and transfers (week 9)

```bash
unzip ~/ics0021/09/kaev.zip -d ~/ics0021/09/kaev
cd ~/ics0021/09
tar -cf kaev.tar kaev                 # plain archive; keep the archive OUTSIDE the dir you archive
tar -czf kaev.tar.gz kaev             # gzip-compressed
tar -tf kaev.tar | head ; ls -l kaev.tar kaev.tar.gz     # the .gz must be smaller
tar -xf kaev.tar -C /tmp/test         # extract elsewhere

{ time cp kaev.tar /tmp/ ; } 2>> benchmarks.txt
{ time rsync -a kaev.tar user@host:/tmp/ ; } 2>> benchmarks.txt
df kaev.tar /tmp ; findmnt -T /tmp     # same filesystem? mv is instant only within one filesystem
```

Label each result in benchmarks.txt, for example `echo '=== kaev.tar cp ===' >> benchmarks.txt` before each timing. A mv on the same filesystem only renames the directory entry. Across filesystems it copies then deletes.

### E4. firewalld (week 10)

Always test temporary changes first (`--timeout 15m`), then add `--permanent` or run `firewall-cmd --runtime-to-permanent`.

```bash
firewall-cmd --get-active-zones ; firewall-cmd --list-all
echo $SSH_CONNECTION                  # shows your client/gateway IP

# drop the gateway silently, with higher priority (lower number is evaluated first)
sudo firewall-cmd --permanent --add-rich-rule='rule priority=-10 family=ipv4 source address=192.168.42.166 port port=4242 protocol=tcp drop'
# reject everybody else in the subnet explicitly
sudo firewall-cmd --permanent --add-rich-rule='rule priority=0 family=ipv4 source address=192.168.42.0/24 port port=4242 protocol=tcp reject'
sudo firewall-cmd --reload ; sudo firewall-cmd --list-rich-rules

# port translation: 80 -> 8080 on the same host (and allow the target port)
sudo firewall-cmd --permanent --add-forward-port=port=80:proto=tcp:toport=8080
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload

# block ping from a subnet, with explicit denial
sudo firewall-cmd --add-rich-rule='rule family=ipv4 source address=192.168.42.0/24 icmp-type name=echo-request reject'
```

Drop means no answer at all (client times out). Reject sends an ICMP error (client gets connection refused immediately). Panic mode (`--panic-on`, `--panic-off`, `--query-panic`) drops all traffic, including your SSH session.

A persistent listener on 8080, as a systemd unit /etc/systemd/system/listener8080.service:

```ini
[Unit]
Description=Test listener on 8080
After=network.target

[Service]
ExecStart=/usr/bin/python3 -m http.server 8080 --directory /srv
Restart=always

[Install]
WantedBy=multi-user.target
```

Then `sudo systemctl daemon-reload && sudo systemctl enable --now listener8080`, and verify with `ss -tlnp | grep 8080`.

Panic-mode script:

```bash
#!/bin/bash
journalctl -f -n 0 -u sshd.service -o cat \
  | grep --line-buffered -E 'Failed password|Invalid user|authentication failure' \
  | while read -r _; do
      firewall-cmd --panic-on
      sleep 8
      firewall-cmd --panic-off
    done
```

See the example failures first with `journalctl -u sshd | grep -i fail`, and adapt the pattern to what the logs really say. `-n 0` means only new lines, and `grep --line-buffered` stops the pipe from stalling. Test it with a safe plan: run it in tmux, trigger a failure from another machine, and make sure `--panic-off` always runs.

## F. Miscellaneous (weeks 11-15)

### F1. Package management (week 11)

```bash
rpm -qf $(which figlet)               # which package owns this file
rpm -V figlet                         # verify: shows modified, missing, corrupted files
sudo dnf reinstall figlet             # restores damaged files (or: rpm -Uvh --replacepkgs pkg.rpm)

sudo rpm -i qrencode-*.rpm            # fails: dependency (library) missing
sudo dnf install ./qrencode-*.rpm     # dnf resolves and installs the missing dependency
rpm -qp --requires pkg.rpm ; rpm -qpl pkg.rpm ; rpm -qip pkg.rpm

dnf history ; dnf history info N      # find the transaction that installed sl
sudo dnf history undo N               # revert just that transaction

dnf provides '*/bin/foo' ; dnf repolist --all ; ls /etc/yum.repos.d/
```

RPM does not resolve dependencies and DNF does. `rpm -q` queries installed packages, `rpm -qp` queries a file. Config files marked `%config(noreplace)` are not overwritten on upgrade.

### F2. Building the noarch RPM (week 11 homework)

```bash
sudo dnf install -y rpm-build rpmdevtools systemd-rpm-macros
rpmdev-setuptree                      # creates ~/rpmbuild/{SOURCES,SPECS,...}
# put the four files in ~/rpmbuild/SOURCES, spec in ~/rpmbuild/SPECS
rpmbuild -ba ~/rpmbuild/SPECS/ics0021-permissions.spec
cp ~/rpmbuild/RPMS/noarch/*.noarch.rpm ~/ics0021/11/   # exactly one rpm there
```

Spec skeleton:

```spec
Name:      ics0021-permissions
Version:   1.0
Release:   1%{?dist}
Summary:   Apply file permissions from a config file
License:   MIT
BuildArch: noarch
Source0:   ics0021-permissions.sh
Source1:   ics0021-permissions.conf
Source2:   ics0021-permissions.service
Source3:   ics0021-permissions.timer
Requires:  bash, coreutils
BuildRequires: systemd-rpm-macros
%{?systemd_requires}

%description
Applies permissions from a config file to files in a directory.

%install
install -Dm755 %{SOURCE0} %{buildroot}/usr/libexec/ics0021-permissions.sh
install -Dm644 %{SOURCE1} %{buildroot}/etc/ics0021-permissions.conf
install -Dm644 %{SOURCE2} %{buildroot}%{_unitdir}/ics0021-permissions.service
install -Dm644 %{SOURCE3} %{buildroot}%{_unitdir}/ics0021-permissions.timer
install -d %{buildroot}/var/lib/ics0021-permissions/files

%post
%systemd_post ics0021-permissions.timer
%preun
%systemd_preun ics0021-permissions.timer
%postun
%systemd_postun_with_restart ics0021-permissions.timer

%files
/usr/libexec/ics0021-permissions.sh
%config(noreplace) /etc/ics0021-permissions.conf
%{_unitdir}/ics0021-permissions.service
%{_unitdir}/ics0021-permissions.timer
%dir /var/lib/ics0021-permissions
%dir /var/lib/ics0021-permissions/files
```

The service is `Type=oneshot` with `ExecStart=` set to the exact command given in the task. The timer has `OnCalendar=minutely`, `AccuracySec=1s` and `[Install] WantedBy=timers.target`. Check units with `systemd-analyze verify file.service file.timer`, and the package with `rpm -qpl`, `rpm -qp --requires` and `rpm -qp --configfiles`. `%systemd_post` only enables the unit if a preset says so. If the task demands it be enabled after install, either ship a preset file (/usr/lib/systemd/system-preset/) or use `systemctl enable --now` in `%post`.

### F3. SELinux (week 12)

```bash
getenforce ; sestatus ; ls -Z /path ; ps -eZ | grep name ; semanage port -l | grep 8123
sudo restorecon -Rv /path                    # restore the label policy says it should have
sudo semanage fcontext -a -t TYPE '/srv/x(/.*)?' ; sudo restorecon -Rv /srv/x   # persistent label
sudo chcon -t TYPE file                      # temporary label only (lost by restorecon)
sudo setsebool -P httpd_can_network_connect on     # booleans
sudo ausearch -m AVC,USER_AVC -ts recent -c ics0021-selinux
sudo sealert -a /var/log/audit/audit.log
```

Homework approach (service blocked by SELinux): the base module already declares the types, so write a separate module that only `require`s them and adds allow rules. Loop: start the service, read the denials, add the rules, rebuild, reload, repeat until the service works.

```bash
sudo systemctl restart ics0021-selinux-app
sudo ausearch -m AVC,USER_AVC -ts recent -c ics0021-selinux | audit2allow      # shows the missing rules
ls /usr/local/src/ics0021-week12/                                               # find the real type names
```

myapp.te (replace the placeholders with the real names from the denials and the supplied policy):

```te
module myapp 1.0;

require {
    type APP_DOMAIN_t;
    type CONFIG_TYPE_t;
    type LOG_TYPE_t;
    type STATE_TYPE_t;
    class file { read open getattr append write };
    class dir { search getattr add_name write };
}

allow APP_DOMAIN_t CONFIG_TYPE_t:file { read open getattr };
allow APP_DOMAIN_t LOG_TYPE_t:file { open append getattr write };
allow APP_DOMAIN_t STATE_TYPE_t:file { open read write create getattr };
```

```bash
checkmodule -M -m -o myapp.mod myapp.te
semodule_package -o myapp.pp -m myapp.mod
sudo semodule -i myapp.pp ; sudo semodule -l | grep myapp
# or, with macros: make -f /usr/share/selinux/devel/Makefile myapp.pp
```

Never use `audit2allow -M` blindly on the whole audit log, because it never creates types and may allow too much. Disabling SELinux, setting the domain permissive, or running the service unconfined does not count. Verify with `getenforce` showing Enforcing, `sudo restorecon -Rv /etc/ics0021-selinux /var/lib/ics0021-selinux /var/log/ics0021-selinux`, then `sudo systemctl restart ics0021-selinux-app`, and test the service on 127.0.0.1:8123. Optional port label: `sudo semanage port -m -t PORT_TYPE_t -p tcp 8123` (use `-a` if it has no label).

Practice exercise (new file type, 403 for one file): write a .te that declares `type week12_secret_t;` with `files_type(week12_secret_t)`, and a .fc entry for the file, and build with the devel Makefile. Load with `semodule -i`, then `restorecon -v /srv/week12-web/policy.txt`. httpd\_t has no allow rule for the new type, so reads are denied. Test with `curl -I http://127.0.0.1:18081/policy.txt`.

### F4. Storage (week 13): LVM + swap on /dev/vdb

Triple-check the device name. Never touch /dev/vda.

```bash
lsblk -f
sudo parted -s /dev/vdb mklabel gpt
sudo parted -s /dev/vdb mkpart lvm 1MiB 6657MiB          # ~6.5 GiB for LVM
sudo parted -s /dev/vdb mkpart swap 6657MiB 8193MiB      # 1.5 GiB for swap
sudo parted -s /dev/vdb set 1 lvm on
sudo udevadm settle ; lsblk /dev/vdb

sudo pvcreate /dev/vdb1
sudo vgcreate vgdata /dev/vdb1
sudo lvcreate -L 5G -n data vgdata
sudo mkfs.ext4 /dev/vgdata/data
sudo mkdir -p /mnt/ics0021-data
sudo mkswap /dev/vdb2
sudo swapon /dev/vdb2

sudo blkid /dev/vgdata/data /dev/vdb2         # copy the UUIDs
```

Add to /etc/fstab (`sudo vi /etc/fstab`):

```
UUID=<uuid-of-lv>    /mnt/ics0021-data  ext4  defaults  0 2
UUID=<uuid-of-swap>  none               swap  defaults  0 0
```

```bash
sudo systemctl daemon-reload
sudo mount -a ; findmnt /mnt/ics0021-data ; swapon --show ; df -h /mnt/ics0021-data
```

Run `mount -a` before any reboot. A broken fstab can stop the boot. `nofail` plus `x-systemd.device-timeout=5s` lets boot continue when a disk is missing. If /dev/vdb has leftovers, destroy them with `sudo wipefs -a /dev/vdb` (it is allowed in the task).

Shrinking (practice): unmount, `e2fsck -f`, `resize2fs /dev/vg/lv 1G` first and then `lvreduce -L 1G`. Growing: `lvextend -r -L +1G /dev/vg/lv` (`-r` also resizes the filesystem). LUKS: `cryptsetup luksFormat`, `cryptsetup open`, `mkfs`, `mount`, and `cryptsetup close`, with /etc/crypttab for boot.

### F5. Boot process (week 14)

```bash
sudo grubby --update-kernel ALL --args=ipv6.disable=1
sudo reboot
cat /proc/cmdline ; cat /sys/module/ipv6/parameters/disable ; ip -6 addr     # 1 and no IPv6 addresses
sudo grubby --info ALL ; sudo grubby --update-kernel ALL --remove-args=ipv6.disable=1
```

Use grubby, never edit the generated grub.cfg by hand.

Unpack initramfs:

```bash
mkdir -p ~/ics0021/14/initramfs-unpacked ; cd ~/ics0021/14/initramfs-unpacked
sudo lsinitrd --unpack /boot/initramfs-$(uname -r).img        # dracut tool, extracts into the current directory
ls usr etc
# alternative: skipcpio the early microcode, then decompress the rest
sudo /usr/lib/dracut/skipcpio /boot/initramfs-$(uname -r).img | zcat | cpio -idmv
sudo chown -R $USER: .
```

If zcat fails, the image uses another compression (check with `file`, try `zstdcat`). `lsinitrd /boot/initramfs-$(uname -r).img | less` only lists the contents.

Recovery procedures (console access):

- Emergency shell: in GRUB press `e`, append `systemd.unit=emergency.target` to the `linux` line, `Ctrl+x`. Then `mount -o remount,rw /` and fix the config (often /etc/fstab).
- Reset root password: append `rd.break` to the `linux` line, `Ctrl+x`. Then `mount -o remount,rw /sysroot`, `chroot /sysroot`, `passwd root`, `touch /.autorelabel`, `exit`, `exit`.
- Fix a broken fstab: `findmnt --verify`, edit, `mount -a`.
- Failed units at boot: `systemctl --failed`, `journalctl -b -p err`, `journalctl -xb`.

### F6. Web server, reverse proxy and containers (week 15)

Nginx static site:

```bash
sudo dnf install -y nginx
echo '<h1>Hello</h1>' | sudo tee /usr/share/nginx/html/index.html
sudo nginx -t                                   # test the config, always
sudo systemctl enable --now nginx
sudo firewall-cmd --permanent --add-service=http ; sudo firewall-cmd --reload
curl -I http://localhost/
```

Reverse proxy for HedgeDoc on /hedgedoc/ (a file such as /etc/nginx/conf.d/hedgedoc.conf):

```nginx
server {
    listen 80;
    location /hedgedoc/ {
        proxy_pass http://127.0.0.1:3000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection upgrade;
    }
}
```

Bind the container to localhost only so it is reachable only through nginx: `-p 127.0.0.1:3000:3000`. SELinux blocks nginx from proxying by default: `sudo setsebool -P httpd_can_network_connect on`. Test with `curl -I http://localhost/hedgedoc/`. Remove the default server block listening on port 80 if it conflicts (`nginx -t` will tell you).

Container lifecycle with Podman (Docker syntax is identical):

```bash
podman pull IMAGE
podman build -t myimage .                   # from a Containerfile/Dockerfile
podman run -d --name app -p 127.0.0.1:3000:3000 IMAGE
podman ps -a ; podman logs app ; podman exec -it app sh
podman stop app ; podman rm app ; podman rmi IMAGE
podman system prune -a                      # purge unused resources
```

Containers share the host kernel and run as isolated processes, unlike VMs, which emulate full hardware and run their own kernel. Compose describes multi-service apps and Kubernetes orchestrates many containers. Podman can run rootless, whereas Docker's daemon runs as root.

## G. Quick self-test before the exam

Redo these on a fresh VM without looking at this guide, and time yourself:

1. Create a user with a home, add them to a new group, give the group a sudo rule, and verify with `sudo -l -U`.
2. Write the five find commands from B1 against your own planted files.
3. Write the permissions script from memory and `shellcheck` it.
4. Write crontab lines for five random schedules from C2.
5. Fix a broken systemd unit using only journalctl and systemctl cat.
6. Make a logrotate config and validate it with `logrotate -d`.
7. Firewalld: drop one IP, reject its subnet, and forward 80 to 8080.
8. Partition a disk, create LVM, mount it persistently via fstab, and enable swap.
9. Add a kernel argument with grubby, reboot, and verify.
10. Diagnose an SELinux denial with ausearch and write a small policy module.

---

## PART 2: EXPLAINED PROPERLY (concepts, worked examples, likely causes of failure)

Part 1 (everything above) is the what-to-type. Part 2 is the why, so that when a task is worded differently or a command fails, you can still solve it. Each chapter has: the idea in plain words, a worked example with the expected output, the most common mistakes, and what to check when it does not work.

## Chapter 1: Linux basics you must be comfortable with

### 1.1 How a command is built

```bash
ls -l /etc          # command = ls, option = -l, argument = /etc
```

- A command may succeed or fail. The result is its exit status: `0` means success, anything else means failure. Show it with `echo $?` straight after the command.
- Chain commands: `A ; B` runs B always, `A && B` runs B only if A succeeded, `A || B` runs B only if A failed.
- `sudo COMMAND` runs one command as root. `sudo -i` opens a root shell. `su - USER` becomes another user with their full environment.
- Tab key completes names and shows options. Arrow-up repeats old commands. `Ctrl+R` searches your history. `Ctrl+C` stops a running command. `history | grep word` finds an old command.

### 1.2 Where things live

| Path | What is there | Typical exam use |
| --- | --- | --- |
| /etc | Configuration files | sshd, chrony, fstab, sudoers.d, rsyslog.d, logrotate.d, anacrontab |
| /var/log | Log files | logrotate, rsyslog, firewalld log |
| /var/lib | Program data | RPM target dirs, container data |
| /home | User home directories | planted files, \~/exam, \~/ics0021 |
| /usr | Installed programs and libraries | find tasks, RPM files |
| /usr/lib/systemd/system | Unit files that come with packages | RPM unit files |
| /etc/systemd/system | Unit files you create | your own services and timers |
| /tmp and /dev/shm | Temporary files (often memory-backed tmpfs) | planted suspicious executables |
| /proc | Live information about processes and the kernel | /proc/PID/cwd, /proc/cmdline |
| /dev | Device files | /dev/vdb disk |
| /mnt, /srv | Mount points and served data | LVM mount, web content |
| /boot | Kernel and initramfs | grubby, initramfs unpack |

Paths starting with `/` are absolute and work from anywhere. Paths without it are relative to the current directory (`pwd` shows where you are). `~` is your home, `.` is here, `..` is one level up.

### 1.3 Redirection and pipes (and the classic sudo trap)

| Symbol | Meaning | Example |
| --- | --- | --- |
| > | Send output to a file, replacing it | `ls > list.txt` |
| >> | Append output to a file | `echo line >> list.txt` |
| 2> | Send error messages to a file | `find / -name x 2> /dev/null` |
| 2>&1 | Send errors to the same place as normal output | `cmd > all.txt 2>&1` |
| pipe | Feed the output of one command into the next | `ps aux, then grep sshd` |
| tee | Write to the screen and a file | `echo hi, then tee file` |

The trap that wastes the most time: `sudo echo text > /etc/file` FAILS with permission denied, because the shell opens the file as you, before sudo starts. Use one of these instead:

```bash
echo 'pool 0.pool.ntp.org iburst' | sudo tee -a /etc/chrony.conf     # -a means append
sudo tee /etc/rsyslog.d/10-x.conf <<'EOF'
local0.*  /var/log/x.log
EOF
sudo vi /etc/chrony.conf                                              # or just edit with sudo
```

`/dev/null` throws output away. `2> /dev/null` hides noisy permission-denied lines from `find`.

### 1.4 Text tools you will use constantly

```bash
grep word FILE                  # lines containing word
grep -i word FILE               # ignore case
grep -v word FILE               # lines NOT containing word
grep -E 'a|b' FILE              # either a or b (extended regex)
grep -r word /etc               # search all files below a directory
grep -c word FILE               # count matching lines
wc -l FILE                      # count lines
head -n 5 FILE ; tail -n 5 FILE # first / last lines
tail -f FILE                    # follow a log live (Ctrl+C to stop)
sort FILE ; sort | uniq -c      # sort, then count duplicates
cut -d: -f1,3 /etc/passwd       # fields 1 and 3 split by colon
awk -F: '$3>=1000 {print $1}' /etc/passwd    # names of users with UID 1000 or more
sed 's/old/new/g' FILE          # print with replacement
sed -i 's/old/new/g' FILE       # change the file in place
```

Worked example: how many failed SSH logins came from each address?

```bash
sudo journalctl -u sshd | grep -i 'failed password' | grep -oE '[0-9]+[.][0-9]+[.][0-9]+[.][0-9]+' | sort | uniq -c | sort -rn
```

Read it left to right: take the sshd log, keep lines with failed password, pull out the IP address, sort, count duplicates, show the biggest first.

### 1.5 Editing files: vi survival kit

The default editor on Rocky is vi (vim). It has modes, which is what confuses people.

| Key | What it does |
| --- | --- |
| i | Enter INSERT mode (now you can type). Press `a` to type after the cursor, `o` for a new line below. |
| Esc | Leave insert mode (always press this before typing a command) |
| :wq then Enter | Save and quit |
| :q! then Enter | Quit without saving |
| :w | Save and stay |
| /word then Enter | Search; press `n` for the next match |
| dd | Delete the current line; `3dd` deletes 3 |
| yy then p | Copy a line, then paste it below |
| u | Undo |
| G / gg | Jump to the end / beginning of the file |
| :set number | Show line numbers |

If the file is read-only you opened it without sudo. Quit with `:q!` and reopen with `sudo vi FILE`. If nano is installed, `sudo nano FILE` is easier: Ctrl+O saves, Ctrl+X exits. `visudo` uses vi too.

### 1.6 Using manual pages fast

```bash
man 5 fstab              # section 5 = file formats; man 8 = admin commands; man 1 = user commands
man -k firewall          # search man page titles by keyword (needs the man database)
man systemd.service      # unit file options
```

Inside a man page: `/word` searches, `n` next match, `N` previous, `q` quits. Look at EXAMPLES and the OPTIONS list first. Config files have their own page in section 5, for example `man 5 crontab`, `man 5 sudoers`, `man 5 logrotate.conf`, `man 5 chrony.conf`, `man 5 sshd_config`, `man 5 firewalld.richlanguage`, `man 5 systemd.timer`.

### 1.7 Quoting and variables

- Single quotes keep text exactly as written: `echo '$HOME'` prints `$HOME`.
- Double quotes allow variables: `echo "$HOME"` prints your home path.
- Always put quotes around variables in scripts: `"$file"` so names with spaces do not break.
- Set a variable with no spaces: `name=value`. Read it with `$name`. Run a command and keep its output with `x=$(date)`.
- Wildcards: `*` any text, `?` one character, `[0-9]` one digit, `{a,b}` brace list.

### 1.8 Common first-day mistakes

| Mistake | Result | Fix |
| --- | --- | --- |
| Forgetting sudo on system files | Permission denied | Add sudo |
| `sudo echo x > file` | Permission denied | `echo x, then sudo tee file` |
| Editing a config and not reloading | Change has no effect | `systemctl reload/restart NAME` |
| Editing a unit file and not running daemon-reload | Old unit still used | `sudo systemctl daemon-reload` |
| `usermod -G group user` without -a | User loses all other groups | Use `-aG` |
| Spaces around = in a variable | Command not found | `x=5`, not `x = 5` |
| Wrong disk name | Data destroyed | `lsblk -f` first, never touch /dev/vda |
| Typing a path from memory | No such file | Tab-complete, or `ls` first |

## Chapter 2: Users, groups, sudo, permissions, ACLs and find

### 2.1 The idea

Every file and every process belongs to a user (UID) and a group (GID). The kernel decides access by comparing the process's user and groups with the file's owner, group and permission bits. Names are only labels: the numbers matter. If a file's group number has no name in /etc/group, `ls -l` shows the bare number (a classic sign of a planted or orphaned file, found with `find -nogroup`).

| File | Holds | Format |
| --- | --- | --- |
| /etc/passwd | Accounts | name:x:UID:GID:comment:home:shell |
| /etc/shadow | Password hashes and aging (root only) | name:hash:lastchange:min:max:warn:inactive:expire |
| /etc/group | Groups | name:x:GID:member1,member2 |
| /etc/sudoers and /etc/sudoers.d/ | Who may use sudo | edited only with visudo |

UID 0 is root. Ranges: below 1000 are system accounts, 1000 and up are regular users. A normal account that has UID 0 is a backdoor.

### 2.2 Worked example: add a developer who may restart nginx

Task: create group `devs`, user `anna` in it, and let `devs` run `systemctl restart nginx` with sudo and no password.

```bash
sudo groupadd devs
sudo useradd -m -G devs anna
sudo passwd anna
echo '%devs ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx' | sudo tee /etc/sudoers.d/devs
sudo chmod 440 /etc/sudoers.d/devs
sudo visudo -c                    # syntax check of all sudoers files
id anna                           # expected: ... groups=1001(anna),1002(devs)
sudo -l -U anna                   # expected: shows the NOPASSWD restart rule
```

In sudoers, `%name` means a group, and the pattern is WHO WHERE=(AS-WHOM) COMMANDS. `ALL=(ALL) ALL` is full power. A syntax error in a sudoers file can lock you out of sudo, so always use `visudo -c` or `visudo -f`.

### 2.3 Worked example: investigate a suspicious account

What to look for, in order:

1. `awk -F: '$3==0' /etc/passwd` shows every UID 0 account (only root should appear).
2. `awk -F: '$3>=1000 {print $1,$3,$6,$7}' /etc/passwd` lists regular accounts with home and shell. Look for odd names, a home that does not exist or lives in /tmp or /var, and shells like /bin/bash on service-style accounts.
3. `ls -la /home` shows leftover homes and who owns them.
4. `last` and `lastlog` show who logged in recently. `sudo lastb` shows failed attempts.
5. `sudo ls -la /home/NAME/.ssh` and `cat authorized_keys` shows unknown SSH keys.
6. `sudo grep -r NAME /etc/sudoers /etc/sudoers.d/` shows hidden sudo rights.
7. `sudo passwd -S NAME` and `sudo chage -l NAME` show password state.

The report needs: account name, UID, home, one finding, the command, and the relevant output. Copy the command and its real output into the file. Then remove with `sudo userdel -r NAME` and verify with `getent passwd NAME`, `getent group NAME`, `ls -d /home/NAME`.

### 2.4 Permission bits, explained with examples

```
-rw-r----- 1 hwuser1 hwgroup1 120 Dec 12 10:00 file1
^^^^^^^^^^
|\_/\_/\_/
| |  |  +-- others: ---  (no access)
| |  +----- group:  r--  (read)
| +-------- owner:  rw-  (read, write)
+---------- type: - file, d directory, l symlink
```

| Bit | On a file | On a directory |
| --- | --- | --- |
| r (4) | read contents | list names |
| w (2) | change contents | create, delete, rename entries |
| x (1) | run as a program | enter it (cd) and reach things inside |

Two consequences people forget: to read `/a/b/file` you need execute (x) on every directory in the path, and to delete a file you need write on the DIRECTORY, not on the file.

Special bits:

| Bit | Octal | Effect | Example |
| --- | --- | --- | --- |
| setuid | 4000 | Program runs as the file's owner | `find / -perm -4000` lists them |
| setgid | 2000 | On a directory: new files inherit the directory's group | `chmod g+s /srv/team` |
| sticky | 1000 | In a directory, only the owner may delete their files | /tmp has it (drwxrwxrwt) |

Quick conversions: 644 = rw-r--r--, 640 = rw-r-----, 600 = rw-------, 755 = rwxr-xr-x, 750 = rwxr-x---, 700 = rwx------, 777 = everything, 570 = r-xrwx---.

Task wording to mode: owner can read and modify = rw (6); group may only read = r (4); everyone else nothing = 0, so 640. Owner can read and execute = r-x (5); group full = 7; others none = 0, so 570.

### 2.5 umask in plain words

New files start at 666 and new directories at 777, then the umask bits are removed. umask 022 gives files 644 and directories 755. umask 027 gives files 640 and directories 750. umask 007 gives files 660 and directories 770. Show it with `umask`. Set it for one login with `umask 027`, and permanently by adding that line to the user's `~/.bashrc` (or /etc/profile.d/ for everyone). A `umask` typed in a shell is lost when you leave it.

### 2.6 ACLs in plain words

Plain permissions have only one owner, one group and others. An ACL adds extra named users or groups to one file.

```bash
sudo setfacl -m u:bob:rw file       # bob gets read-write
sudo setfacl -m g:team:r file       # a group gets read
sudo setfacl -m u:eve:--- file      # eve explicitly gets nothing
sudo setfacl -d -m u:bob:rwx dir    # DEFAULT ACL: new files in dir inherit it
sudo setfacl -x u:bob file          # remove bob's entry
sudo setfacl -b file                # remove all ACLs
getfacl file
```

Expected getfacl output after the first and third commands:

```
# file: file
# owner: root
# group: root
user::rw-
user:bob:rw-
user:eve:---
group::r--
mask::rw-
other::r--
```

The `mask` is a ceiling for all named entries and the group. If a named user shows `#effective:r--` the mask is too low; fix it with `setfacl -m m::rw file`. A `+` at the end of the mode in `ls -l` means an ACL exists. If the file lives in a home directory with mode 700, other users still cannot reach it, so the grader may check the ACL entries rather than real access.

### 2.7 find, explained

`find WHERE CONDITIONS ACTION`. Conditions are joined with AND by default; `-o` means OR; `!` means NOT.

| Condition | Meaning |
| --- | --- |
| -type f / d / l | regular file / directory / symlink |
| -name 'x\*' / -iname | name pattern (quote it) / ignoring case |
| -maxdepth 1 | only directly inside the start folder |
| -user U / -group G | owned by |
| -nouser / -nogroup | owner or group number has no name |
| -perm 644 | exactly this mode |
| -perm -u=r | all of these bits are set |
| -perm /111 | any of these bits is set |
| -size +1048575c | bigger than N bytes (c = bytes, k, M) |
| -mtime -2 | modified in the last 2 days |
| -newer FILE | newer than FILE |
| -path P -prune -o ... -print | skip path P |
| -exec CMD {} ; | run a command per result |

Read the task words carefully: directly under means `-maxdepth 1`; not /usr/local means `-path /usr/local -prune -o ... -print`; memory-backed filesystem means a tmpfs such as /dev/shm (check with `findmnt -t tmpfs`); numeric group with no name means `-nogroup`; owner cannot read means `! -perm -u=r`; at least 1 MiB means `-size +1048575c` (do not use `-size 1M`, it rounds up).

When output is flooded with permission errors, add `2> /dev/null` at the end. When a result list is long, narrow with more conditions. To save the command, put exactly one `find` per line in the order the task asks.

### 2.8 Likely causes when it does not work

| Symptom | Likely cause | Check or fix |
| --- | --- | --- |
| user cannot read file though 644 | Missing x on a directory in the path | `namei -l /path/to/file` |
| user still cannot write after being added to a group | Session has old groups | Log out and in, or `newgrp GROUP`; check `id USER` |
| setfacl entry has no effect | Mask too low | `getfacl`, then `setfacl -m m::rwx FILE` |
| new files do not get the directory's group | setgid missing | `chmod g+s DIR` |
| `userdel` says user is logged in or in use | Running processes | `sudo pkill -u USER`, then retry |
| sudo rule not applied | Wrong order or syntax; later rule overrides | `sudo visudo -c`, `sudo -l -U USER` |
| find shows nothing | Quoting or wrong start path | Quote patterns with single quotes, test pieces one at a time |
| chmod: Operation not permitted | You do not own the file | Use sudo |

## Chapter 3: Bash scripting, cron and anacron

### 3.1 A script, line by line

```bash
#!/bin/bash                                  # 1. shebang: which program runs this file
if [[ $# -ne 2 ]]; then                      # 2. $# = number of arguments; -ne = not equal
    echo 'Usage: ./s.sh FILE DIR' >&2        # 3. message to stderr (the error stream)
    exit 1                                   # 4. leave with a failure code
fi
list=$1 ; dir=$2                             # 5. $1 and $2 = first and second argument
while read -r name mode; do                  # 6. read each line, split on spaces into two variables
    if [[ -e $dir/$name ]]; then             # 7. -e = path exists
        chmod "$mode" "$dir/$name"           # 8. quotes protect names with spaces
    else
        echo "Missing: $name" >&2            # 9. report and keep going (no exit here)
    fi
done < "$list"                               # 10. feed the file into the loop
exit 0                                       # 11. success
```

Run it: `chmod +x s.sh` then `./s.sh perms.txt /tmp/dir`. Show the exit status with `echo $?`. Check syntax with `bash -n s.sh` and style problems with `shellcheck s.sh`.

### 3.2 Bash building blocks

| Need | Syntax |
| --- | --- |
| Arguments | `$1 $2` ..., `$#` count, `$@` all, `$0` script name |
| If | `if [[ cond ]]; then ... elif ...; else ...; fi` |
| Test a file | `-e` exists, `-f` regular file, `-d` directory, `-r -w -x` access, `-s` not empty |
| Compare numbers | `-eq -ne -lt -le -gt -ge` |
| Compare text | `==  !=  -z` (empty)  `-n` (not empty) |
| For loop | `for f in /etc/*.conf; do echo "$f"; done` |
| Count loop | `for i in {1..5}; do echo $i; done` |
| While loop | `while read -r line; do ...; done < file` |
| Function | `log() { echo "$(date) $1"; }` then `log hello` |
| Math | `x=$((2 + 3))` |
| Command output in a variable | `today=$(date +%F)` |
| Stop on first error | `set -e` (and `set -u` for unset variables, `set -o pipefail` for pipes) |
| Clean up on exit | `trap 'rm -f "$tmp"' EXIT` |
| Temporary file | `tmp=$(mktemp)` |
| Options | `while getopts 'a:b' opt; do case $opt in a) A=$OPTARG;; b) B=1;; esac; done` |

Print errors to the error stream with `echo message >&2`. Real scripts should exit non-zero on failure and zero on success. The permissions task wanted: missing arguments gives an error and a non-zero exit; a missing target file gives a message with the file name but processing continues; the overall exit is success when valid files were handled.

### 3.3 Likely causes when a script fails

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Permission denied when running | No execute bit | `chmod +x script.sh` |
| command not found: ./s.sh | Wrong directory | Use the full path or `cd` first |
| bad interpreter | Windows line endings or wrong shebang | `sed -i 's/\r$//' s.sh`, check the first line |
| syntax error near unexpected token | Missing `then`, `fi`, `done` or a space inside `[[ ]]` | `bash -n s.sh`; need `[[ $a == b ]]` with spaces |
| Last line of a file is skipped | No trailing newline | \`while read -r a b |
| Works by hand, fails in cron | Cron has a tiny PATH and no profile | Use absolute paths to every command and file |
| File with spaces breaks | Unquoted variable | Quote: `"$file"` |
| Script never stops | Missing `exit` or infinite loop | `Ctrl+C`; check loop condition |

### 3.4 Cron: the five time fields

```
# +------ minute (0-59)
# | +---- hour (0-23)
# | | +-- day of month (1-31)
# | | | +- month (1-12)
# | | | | +- day of week (0-7, 0 and 7 = Sunday, 1 = Monday)
# | | | | |
  * * * * *  command
```

Syntax: `*` any, `,` list (1,15), `-` range (9-17), `/` step (`*/5` every 5th). Day-of-month and day-of-week are ORed when both are restricted, so avoid setting both unless you mean it.

How to read a schedule: `*/5 9-17 * * *` is minute divisible by 5, in hours 9 to 17, every day. `0 12 * 6-8 *` is minute 0 of hour 12, in June to August. `5 0 1-31/3 * *` is 00:05 on day 1, 4, 7, 10 and so on.

| Where | Format | Notes |
| --- | --- | --- |
| User crontab (`crontab -e`) | 5 fields + command | Runs as that user |
| /etc/crontab and /etc/cron.d/\* | 5 fields + USER + command | Extra user column |
| /etc/cron.daily, hourly, weekly | Executable scripts | Run by anacron or cron |
| /etc/anacrontab | period delay id command | For machines that are not always on |

Anacron fields: period in days (1 daily, 7 weekly), delay in minutes after anacron starts, a unique job id, then the command. It remembers last run times in /var/spool/anacron/ and runs missed jobs later. Test a line by running its command by hand first.

### 3.5 Likely causes when cron does not run

| Cause | Check |
| --- | --- |
| crond not running | `systemctl status crond` |
| Script not executable or wrong path | Run the exact command from the line by hand |
| Missing newline at the end of a cron file | Add a final empty line |
| `%` used in the command (cron treats it as a newline) | Escape it as `\%` |
| Output lost | Redirect: `command >> /tmp/job.log 2>&1` |
| Wrong user or PATH | Use absolute paths; check `journalctl -u crond` |

## Chapter 4: Processes, systemd, timers and journald

### 4.1 What a process is

A process is a running program with a PID, a parent (PPID), an owner, a state, a nice value, a current directory and open files. Inspect with:

```bash
ps aux                                # all processes
ps -ef --forest                       # as a tree
ps -o pid,ppid,user,ni,stat,%cpu,%mem,cmd -p PID
top    or    htop                     # live view (q to quit)
ls /proc/PID/                         # everything the kernel knows about it
```

| State letter | Meaning |
| --- | --- |
| R | Running or ready to run |
| S | Sleeping, waiting for an event (normal for idle programs) |
| D | Uninterruptible sleep, usually waiting for disk or network I/O |
| T | Stopped (Ctrl+Z or SIGSTOP) |
| Z | Zombie: finished, but parent has not collected its exit status |

Useful /proc files for PID: `cwd` (symlink to working directory), `exe` (symlink to the executable), `fd/` (open files: 0 stdin, 1 stdout, 2 stderr, then others), `status` (state, memory, threads), `io` (read and write counters), `cmdline`, `environ`.

### 4.2 Signals and priority

| Signal | Number | Effect |
| --- | --- | --- |
| SIGTERM | 15 | Ask nicely to quit (default for kill) |
| SIGKILL | 9 | Kill immediately, cannot be caught |
| SIGSTOP | 19 | Pause, cannot be caught |
| SIGCONT | 18 | Resume a stopped process |
| SIGHUP | 1 | Hang up; many daemons reload config |
| SIGINT | 2 | Ctrl+C |

Nice value: from -20 (most priority) to 19 (least). Only root can lower it below 0. `nice -n 10 CMD` starts with 10, `renice -n 15 -p PID` changes it. Jobs in your shell: `CMD &` background, `jobs`, `fg %1`, `bg %1`, `Ctrl+Z` suspend, `kill %1`. Background jobs end when the shell closes; use `nohup`, tmux, or a systemd service to keep them.

### 4.3 systemd: units, states and commands

| Unit type | Purpose |
| --- | --- |
| .service | A program or daemon |
| .timer | Starts a service on a schedule |
| .socket | Starts a service when a connection arrives |
| .target | A group of units (multi-user.target, timers.target) |
| .mount | A mount point |

```bash
systemctl status NAME           # state, recent logs, main PID, loaded file
systemctl start|stop|restart|reload NAME
systemctl enable NAME           # start at boot       (--now = also start immediately)
systemctl disable NAME
systemctl mask NAME             # make it impossible to start; unmask undoes
systemctl is-enabled NAME ; systemctl is-active NAME
systemctl --failed              # everything that failed
systemctl list-units --type=service --state=running
systemctl list-timers
systemctl get-default           # multi-user.target or graphical.target
systemctl daemon-reload         # re-read unit files after you edit them
```

A minimal service file (/etc/systemd/system/hello.service):

```ini
[Unit]
Description=My hello service
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/hello.sh
User=nobody
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Then: `sudo systemctl daemon-reload`, `sudo systemctl enable --now hello`, `systemctl status hello`. Key lines: `ExecStart` must be an absolute path to an executable file; `Type=oneshot` is for run-once jobs; `Restart=` controls auto-restart; `After=` is ordering only, `Requires=` and `Wants=` are dependencies; `WantedBy=` decides which target pulls it in at boot. Never edit files under /usr/lib/systemd/system; create an override with `sudo systemctl edit NAME`.

A timer pair (a .timer plus a .service with the same name):

```ini
# /etc/systemd/system/job.timer
[Unit]
Description=Run job every 10 minutes
[Timer]
OnCalendar=*:0/10
AccuracySec=1s
Persistent=true
[Install]
WantedBy=timers.target
```

Other schedules: `OnCalendar=minutely`, `daily`, `Mon..Fri 09:00`; or relative: `OnBootSec=5min` with `OnUnitActiveSec=10min`. Enable the TIMER: `sudo systemctl enable --now job.timer`. Check calendar syntax with `systemd-analyze calendar '*:0/10'`.

### 4.4 Troubleshooting a failed service: the routine

1. `systemctl status NAME` and read the lines at the bottom: they usually contain the error.
2. `journalctl -u NAME -b --no-pager | tail -50` for more logs. `journalctl -xeu NAME` adds explanations.
3. `systemctl cat NAME` to see the real unit file and any overrides.
4. Fix the cause, then `sudo systemctl daemon-reload` and `sudo systemctl restart NAME`.
5. Confirm: `systemctl is-active NAME`, and that the thing it provides works (a port with `ss -tlnp`, a file, a response with `curl`).

| What the status or log shows | Likely cause | Fix |
| --- | --- | --- |
| status=203/EXEC | ExecStart path wrong or file not executable | Check path, `chmod +x`, absolute path |
| status=200/CHDIR or 217/USER | Working directory or User= does not exist | Create it or fix the name |
| status=1/FAILURE and an error in the log | The program itself failed (bad config, missing file) | Read the program's message in the journal |
| Failed to start, address already in use | Another process already uses the port | `ss -tlnp` and stop the other one |
| Permission denied in the log but file permissions look fine | SELinux denial | `ausearch -m AVC -ts recent`, `ls -Z` |
| Unit file not found or old behaviour after edit | Forgot daemon-reload, or wrong file name or place | `daemon-reload`, `systemctl cat` |
| Unit is masked | Someone masked it | `sudo systemctl unmask NAME` |
| Start request repeated too quickly | Crash loop with Restart= | Fix the crash; `systemctl reset-failed NAME` |
| Service stops when you log out | Started as a shell job, not a unit | Make it a service |

### 4.5 journald and rsyslog

The journal is a binary log collected by systemd. `journalctl` reads it.

```bash
journalctl -b                      # this boot
journalctl -b -1                   # previous boot (needs persistent storage)
journalctl -u sshd                 # one unit
journalctl -p err                  # priority err and worse
journalctl --since '1 hour ago' --until now
journalctl -t TAG                  # by syslog identifier (logger -t)
journalctl -f                      # follow live
journalctl --list-boots
journalctl _COMM=sudo              # by command name
```

Priorities from worst to mildest: emerg, alert, crit, err, warning, notice, info, debug. A rule `authpriv.info` means facility authpriv at info or WORSE. Facilities include auth, authpriv, cron, daemon, kern, mail, syslog, user and local0 to local7 (free for your own apps).

rsyslog rule format: `facility.priority  destination`. Destinations: a file path, `@host:port` for UDP, `@@host:port` for TCP, `*` for all users. Always validate (`rsyslogd -N1`) before restarting. Journals are lost at reboot unless /var/log/journal exists (or `Storage=persistent`).

logrotate directives: `daily|weekly|monthly`, `rotate N`, `compress`, `delaycompress`, `missingok`, `notifempty`, `create 0640 user group`, `maxsize`, `mail ADDR` with `mailfirst`, `postrotate ... endscript`. Test with `logrotate -d FILE` (debug, no changes) and force with `logrotate -f FILE`.

### 4.6 chrony (NTP)

`chronyd` keeps the clock correct. Sources come from `pool` or `server` lines in /etc/chrony.conf. `iburst` speeds up the first sync.

| Command | Shows |
| --- | --- |
| `chronyc sources -v` | Servers; a `^*` marks the one in use |
| `chronyc tracking` | Offset, stratum, sync status |
| `timedatectl` | `System clock synchronized: yes` and the time zone |
| `chronyc makestep` | Force an immediate correction |

Likely causes of no sync: the service is not running or not enabled (`systemctl enable --now chronyd`), a wrong server name or a typo in the config, DNS not working, UDP port 123 blocked outbound, two time services running at once, or you just restarted and need 30 to 60 seconds.

## Chapter 5: Networking, firewalld, SSH, archives and transfers

### 5.1 Networking in plain words

An interface (eth0, ens3) has an IP address with a prefix length (192.168.42.50/24). The /24 says the first 24 bits are the network, so every address 192.168.42.x is on the same local link. Anything else is sent to the default gateway. A wrong prefix makes the machine think far hosts are local (or the reverse), so traffic goes to the wrong place and connectivity breaks.

```bash
ip -br a                       # interfaces and addresses, short form
ip r                           # routing table; the line starting with default is the gateway
ip r get 8.8.8.8               # which route and interface would be used
ping -c 3 HOST                 # is it reachable (ICMP)
ss -tlnp                       # listening TCP sockets and their processes
ss -tnp                        # established TCP connections
nc -l 5000                     # listen on TCP 5000 (server)
nc HOST 5000                   # connect (client); type text, it appears on the server
curl -I http://HOST/           # HTTP headers
dig example.com                # DNS lookup
hostnamectl                    # hostname; change with: sudo hostnamectl set-hostname NAME
nmcli con show ; nmcli dev show
sudo nmcli con mod NAME ipv4.addresses 192.168.42.50/24 ipv4.method manual
sudo nmcli con up NAME
```

Name resolution order is set in /etc/nsswitch.conf: first /etc/hosts, then DNS servers listed in /etc/resolv.conf (NetworkManager manages it; set per connection with `nmcli con mod NAME ipv4.dns 1.1.1.1`).

In `ss -tlnp`: `0.0.0.0:80` means all IPv4 addresses, `127.0.0.1:3000` means local connections only, `[::]:22` means IPv6 all. A service bound to 127.0.0.1 cannot be reached from other machines, which is intended for a reverse-proxy backend.

Likely causes of no connectivity: interface down (`nmcli con up`), wrong prefix or gateway, firewall blocking, service not listening (`ss -tlnp`), service bound to 127.0.0.1 only, wrong port, DNS broken (try the IP address, then `dig`).

Testing a port: if `nc -zv HOST PORT` says refused, the machine answered and nothing listens (or a REJECT rule). If it hangs with no answer, a DROP rule or a path problem is silently discarding packets.

### 5.2 firewalld in plain words

firewalld groups rules into zones; an interface or source belongs to a zone (public by default). Rules allow services (named, like ssh, http) or ports. Anything not allowed in that zone is rejected. There are two layers: runtime (active now, lost on reload or reboot) and permanent (saved). The safest workflow is to test without `--permanent`, then save.

```bash
sudo firewall-cmd --state
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all                          # what is allowed now, in the default zone
sudo firewall-cmd --add-service=http --timeout 15m    # temporary: reverts by itself
sudo firewall-cmd --permanent --add-service=http      # saved, but not active until reload
sudo firewall-cmd --reload                            # activate permanent config
sudo firewall-cmd --runtime-to-permanent              # save what is active now
sudo firewall-cmd --permanent --remove-service=http
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --permanent --add-source=192.168.42.0/24 --zone=trusted
sudo firewall-cmd --get-services                      # names of known services
```

**Rich rules** express conditions and actions. Syntax: `rule [priority=N] family=ipv4 source address=ADDR [port port=P protocol=tcp] ACTION`, where ACTION is accept, drop or reject.

| Action | What the client sees |
| --- | --- |
| accept | Normal connection |
| reject | Immediate refusal (connection refused) |
| drop | Silence, then timeout |

Priority decides order: lower numbers are checked first (default 0). More specific rules must have a lower number than broader ones, or the broad rule wins. Example: drop the gateway 192.168.42.166 at priority -10, reject the whole /24 at priority 0. Verify with `firewall-cmd --list-rich-rules`, and from another VM with `nc -zv HOST 4242` (reject: refused immediately; drop: waits and times out).

**Port forwarding (translation)**: `--add-forward-port=port=80:proto=tcp:toport=8080` redirects connections arriving on 80 to 8080 on the same machine. The target 8080 needs a listener and should be allowed in the zone (`--add-port=8080/tcp`). Nothing should listen on 80 for this to be a real translation.

**Panic mode**: `firewall-cmd --panic-on` drops ALL traffic, including your own SSH session. `--panic-off` ends it; `--query-panic` shows the state. When panic is on you cannot send the off command over SSH, so only automatic scripts (like the 8 second one) bring it back.

Likely causes when a rule does not work: forgot `--reload` after `--permanent`; added to the wrong zone (check `--get-active-zones`); more general rule at a higher-priority number; a typo in the rich rule (the command prints an error); service not listening; for port translation, forgot to open the target port.

### 5.3 SSH explained

SSH gives an encrypted remote shell, file copying and tunnels. Servers prove themselves with host keys (the first connection asks you to trust it; a mismatch later warns of an attack). Users log in with a password or, better, a key pair: the private key stays with you, the public key goes into `~/.ssh/authorized_keys` on the server.

```bash
ssh-keygen -t ed25519                  # make a key pair in ~/.ssh
ssh-copy-id USER@HOST                  # install your public key on the server
ssh USER@HOST ; ssh -p 2222 USER@HOST ; ssh -i ~/.ssh/key USER@HOST
ssh -J JUMPHOST USER@HOST              # via a jump host
scp FILE USER@HOST:/tmp/               # copy
ssh -L 8080:internal:80 USER@HOST      # local forward: localhost:8080 -> internal:80 through HOST
ssh -R 8080:localhost:3000 USER@HOST   # remote forward
ssh -D 1080 USER@HOST                  # SOCKS proxy
```

Client config file (\~/.ssh/config, mode 600):

```
Host myvm
    HostName 10.0.0.5
    User UNI_ID
    Port 22
    IdentityFile ~/.ssh/id_ed25519
    PreferredAuthentications publickey
    ProxyJump jump
```

Then just `ssh myvm`. Server hardening lives in /etc/ssh/sshd\_config and the drop-in directory /etc/ssh/sshd\_config.d/ (first value found wins, so on Rocky a drop-in file name that sorts early overrides the main file). Common settings: `PermitRootLogin no`, `PasswordAuthentication no`, `PubkeyAuthentication yes`, `MaxAuthTries 3`, `AllowUsers USER1 USER2`, `X11Forwarding no`, `Port N`. Always: `sudo sshd -t`, then `sudo systemctl reload sshd`, and test from a second window before closing the first. If you change the Port, also change the firewall and, with SELinux enforcing, `semanage port -a -t ssh_port_t -p tcp N`.

| SSH problem | Likely cause | Fix |
| --- | --- | --- |
| Permission denied (publickey) | Key not installed, wrong file permissions, wrong user | `~/.ssh` 700, authorized\_keys 600, home not group-writable; `ssh -v` for details |
| Connection refused | sshd not running or wrong port | `systemctl status sshd`, `ss -tlnp` |
| Connection timed out | Firewall or network path | `firewall-cmd --list-all`, `ping` |
| Host key changed warning | Server was reinstalled | `ssh-keygen -R HOST`, only if you trust the change |
| Locked out after hardening | Disabled password before key worked | Console access; revert the drop-in |
| Config change ignored | Earlier drop-in wins, or no reload | `sudo sshd -T, then grep` the key; reload |

Do not commit private keys or /etc/ssh/ssh\_host\_\*\_key files anywhere.

### 5.4 tar, gzip and rsync

```bash
tar -cf a.tar DIR            # c = create, f = file name follows
tar -czf a.tar.gz DIR        # z = gzip compress
tar -tf a.tar                # t = list contents
tar -xf a.tar                # x = extract (add -C /target/dir to choose where)
unzip a.zip -d DIR           # extract a zip into DIR
```

Never create the archive inside the directory you are archiving (it would try to include itself). Put it in the parent. Compressed archives of many small files are usually smaller, so `kaev.tar.gz` must be smaller than `kaev.tar`.

`cp a b` copies locally. `rsync -a SRC DEST` copies and preserves attributes, only changing what differs; `rsync -a SRC USER@HOST:/path/` copies over SSH; a trailing slash on SRC means the contents of the directory. `time COMMAND` prints real (wall clock), user and sys times. To record: `{ time cp a b ; } 2>> benchmarks.txt`. Many small files are slow to copy one by one; one big archive is faster, which is the point of the exercise.

`mv` inside one filesystem only renames (instant); across filesystems it copies and deletes. Check with `df FILE1 DIR2` or `findmnt -T PATH`.

## Chapter 6: Packages, storage, boot, SELinux, web and containers

### 6.1 Packages: rpm versus dnf

An RPM is a package file with programs, config files, metadata and dependency information. `rpm` works on single packages and does NOT fetch dependencies; `dnf` talks to repositories (listed in /etc/yum.repos.d/) and resolves dependencies. Think: dnf is the manager, rpm is the low-level database tool.

| Goal | Command |
| --- | --- |
| Install from a repo | `sudo dnf install PKG` |
| Install a local file with dependencies | `sudo dnf install ./file.rpm` |
| Remove | `sudo dnf remove PKG` |
| Update everything | `sudo dnf upgrade` |
| Search | `dnf search WORD`, `dnf info PKG` |
| Which package gives a file or command | `dnf provides '*/bin/CMD'` |
| Which package owns an installed file | `rpm -qf /path/to/file` |
| List files of an installed package | `rpm -ql PKG` |
| List files of an rpm file | `rpm -qpl file.rpm` |
| Package info of an rpm file | `rpm -qip file.rpm` |
| Dependencies of an rpm file | `rpm -qp --requires file.rpm` |
| Verify installed files against the database | `rpm -V PKG` |
| Repair damaged files | `sudo dnf reinstall PKG` |
| Transaction history | `dnf history`, `dnf history info N` |
| Undo one transaction | `sudo dnf history undo N` |
| Enabled repositories | `dnf repolist --all` |

`rpm -V` output: each line is a flag string, then the file. Letters like S (size), 5 (checksum), T (time), M (mode) show what changed; `missing` means the file was deleted; `c` marks a config file. No output means everything matches.

Worked example, broken command: `figlet Hello` fails. Run `rpm -qf $(which figlet)` (which package), `rpm -V figlet` (what is wrong), then `sudo dnf reinstall figlet`, then check `figlet Hello`. Careful: reinstall replaces damaged files but leaves modified config files alone unless they are not marked as config.

Worked example, install fails: `sudo rpm -i qrencode-*.rpm` says a dependency like libqrencode.so is needed. Fix: `sudo dnf install ./qrencode-*.rpm` (dnf downloads the missing dependency). rpm refuses because it will not resolve dependencies.

Worked example, undo a transaction: `dnf history` shows an ID and the command (for example install sl). `dnf history info ID` shows what it installed. `sudo dnf history undo ID` reverses only that one.

**Building your own RPM**: spec file sections are `Name`, `Version`, `Release`, `Summary`, `License`, `BuildArch: noarch`, `Source0..`, `Requires:` (runtime dependencies, for example bash, coreutils), `%description`, `%install` (copy files into %{buildroot}), `%files` (list what the package owns), `%config(noreplace)` for config files (user edits survive upgrades), and the systemd scriptlets `%post`, `%preun`, `%postun`. Build with `rpmbuild -ba SPEC` after `rpmdev-setuptree`. The result appears in \~/rpmbuild/RPMS/noarch/. Inspect with `rpm -qpl`, `rpm -qp --requires`, `rpm -qp --configfiles`. Full skeleton is in section F2.

Common RPM build errors: missing BuildRequires (install the package), a file in %install not listed in %files (error: Installed (but unpackaged) file(s)), a file listed in %files that was not installed (File not found), wrong Source file name or location, tabs and spaces in headings.

### 6.2 Storage: from disk to mounted filesystem

The layers, bottom to top: disk (/dev/vdb), partition table (GPT), partitions (/dev/vdb1), then optionally LVM (physical volume, volume group, logical volume), then a filesystem (ext4, xfs), then a mount point (a folder). Swap is a partition or file used as overflow memory and has no mount point.

| Step | Command | Check |
| --- | --- | --- |
| Look first | `lsblk -f` | Is /dev/vdb empty? |
| GPT label | `sudo parted -s /dev/vdb mklabel gpt` | `parted /dev/vdb print` |
| Partitions | `sudo parted -s /dev/vdb mkpart NAME START END` | `lsblk /dev/vdb` |
| Wait for udev | `sudo udevadm settle` | partitions appear in /dev |
| LVM physical volume | `sudo pvcreate /dev/vdb1` | `pvs` |
| Volume group | `sudo vgcreate vg1 /dev/vdb1` | `vgs` |
| Logical volume | `sudo lvcreate -L 5G -n lv1 vg1` | `lvs` |
| Filesystem | `sudo mkfs.ext4 /dev/vg1/lv1` | `blkid` |
| Mount point | `sudo mkdir -p /mnt/x ; sudo mount /dev/vg1/lv1 /mnt/x` | `df -h /mnt/x` |
| Swap | `sudo mkswap /dev/vdb2 ; sudo swapon /dev/vdb2` | `swapon --show` |
| Make permanent | add lines to /etc/fstab | `sudo mount -a` and `swapon -a` |

Sizes: partition ends use MiB, for example 1MiB to 6657MiB is about 6.5 GiB. The logical volume must fit in the volume group (`vgs` shows free space). The task said at least 5 GiB, so the partition must be larger than 5 GiB.

/etc/fstab has six fields: device, mount point, filesystem type, options, dump (0), fsck order (2 for non-root, 0 for swap).

```
UUID=aaaa-bbbb   /mnt/ics0021-data   ext4   defaults   0 2
UUID=cccc-dddd   none               swap   defaults   0 0
```

Use UUIDs from `blkid`. Test with `sudo mount -a` BEFORE rebooting; any error there would also stop a boot. `nofail` plus `x-systemd.device-timeout=5s` lets the machine boot even if the disk is missing. After editing fstab run `sudo systemctl daemon-reload`.

Resize: grow with `sudo lvextend -r -L +1G /dev/vg1/lv1` (the -r also grows the filesystem). Shrink an ext4 volume in this order: unmount, `e2fsck -f`, `resize2fs DEV 1G`, `lvreduce -L 1G DEV`, then mount. Reversing the order destroys data. XFS cannot shrink.

If `/dev/vdb` already has old signatures: `sudo wipefs -a /dev/vdb` (allowed in the task, never on vda). LUKS: `cryptsetup luksFormat`, `cryptsetup open DEV NAME`, `mkfs` on /dev/mapper/NAME, mount; boot-time unlock goes in /etc/crypttab.

| Storage problem | Likely cause |
| --- | --- |
| /dev/vdb1 does not exist yet | `udevadm settle`, or partition table not written |
| pvcreate says device excluded or has signature | Old data; answer yes or `wipefs -a` |
| lvcreate fails: insufficient free space | Partition smaller than the requested LV |
| mount: wrong fs type | No filesystem yet, run mkfs |
| Boot drops to emergency mode | Bad fstab line; use `findmnt --verify`, fix, reboot |
| swapon: read swap header failed | Forgot mkswap |
| Mounted but gone after reboot | No fstab entry |

### 6.3 The boot process in plain words

Firmware starts the bootloader (GRUB). GRUB loads the kernel and an initramfs (a small temporary root filesystem with the drivers needed to find the real disk). The kernel starts systemd as PID 1, which brings up units until the default target (multi-user.target) is reached. Kernel arguments from the GRUB entry appear in /proc/cmdline.

```bash
sudo grubby --info=ALL                                  # list boot entries
sudo grubby --update-kernel=ALL --args='ipv6.disable=1' # add an argument
sudo grubby --update-kernel=ALL --remove-args='ipv6.disable=1'
cat /proc/cmdline                                       # arguments of the CURRENT boot
```

Changes apply at the next boot, so reboot, then verify (`cat /sys/module/ipv6/parameters/disable` should print 1, `ip -6 addr` should print nothing). Do not hand-edit /boot/grub2/grub.cfg.

Initramfs unpack: `sudo lsinitrd --unpack /boot/initramfs-$(uname -r).img` extracts into the current directory. It may contain an early microcode archive plus the main compressed archive, which is why plain `zcat | cpio` sometimes shows only a small part; `skipcpio` jumps over the first one.

Recovery cases (you need console access):

| Situation | Method |
| --- | --- |
| Boot stops at emergency or maintenance prompt | Read the message, `journalctl -xb`; usually fix /etc/fstab, then `mount -a` and `systemctl default` |
| Root filesystem is read-only in emergency | `mount -o remount,rw /` |
| Root password lost | GRUB: press e, add `rd.break` to the linux line, Ctrl+X; then `mount -o remount,rw /sysroot`, `chroot /sysroot`, `passwd`, `touch /.autorelabel`, `exit`, `exit` |
| Need a shell without the normal system | Add `systemd.unit=emergency.target` |
| A kernel argument broke boot | Pick another entry in GRUB, or edit the line with e (one boot only), then fix with grubby |
| A service blocks boot | `systemctl --failed`, `systemctl disable NAME`, or mask it |

### 6.4 SELinux in plain words

SELinux adds a second permission system. Every file, process and port has a label (context) like `system_u:object_r:httpd_sys_content_t:s0`. The part that matters is the TYPE (the third field, ending in `_t`). Policy rules say which process types may do what to which file types. Even root is limited. A service can have perfect Unix permissions and still be blocked because its process type is not allowed to touch a file with that type.

```bash
getenforce                       # Enforcing, Permissive or Disabled
sestatus
ls -Z FILE                       # file label
ps -eZ | grep httpd              # process label
semanage port -l | grep http     # which port types exist
sudo restorecon -Rv /path        # reset labels to what the policy says
sudo chcon -t TYPE FILE          # TEMPORARY label change
sudo semanage fcontext -a -t TYPE '/srv/web(/.*)?'   # PERSISTENT rule (then restorecon)
sudo setsebool -P BOOLEAN on     # switch a policy option permanently
getsebool -a | grep httpd        # list booleans
sudo ausearch -m AVC,USER_AVC -ts recent             # recent denials
sudo ausearch -m AVC -ts recent | audit2allow        # shows the rule that would permit it
```

**Typical situations and the right fix:**

| Symptom | Cause | Fix |
| --- | --- | --- |
| Web server gets 403 but file permissions are fine | File has wrong type | `sudo semanage fcontext -a -t httpd_sys_content_t '/srv/web(/.*)?'` then `sudo restorecon -Rv /srv/web` |
| Files moved with mv keep the old label | mv keeps the label, cp creates a new one | `restorecon -Rv` |
| Service cannot connect out or to a backend (nginx proxy) | Boolean off | `sudo setsebool -P httpd_can_network_connect on` |
| Service cannot bind a non-standard port | Port has no allowed type | `sudo semanage port -a -t PORT_TYPE -p tcp N` (use -m if it already has a type) |
| Custom daemon blocked, no boolean exists | Policy missing allow rules | Read the denial, write a small policy module (see section F3) |

Simple order of attack: (1) read the denial with ausearch, (2) check whether a label or a boolean fixes it, (3) only then write a module. Never answer with `setenforce 0` or `permissive` when the task says SELinux must stay enforcing. `setenforce 0` lasts until reboot, and /etc/selinux/config changes apply at boot. A module needs: the `module` line, a `require` block naming types and classes, and `allow SOURCE TARGET:CLASS { perms };` rules; build with `checkmodule`, `semodule_package`, then `semodule -i`. After loading, restart the service and read the log again; each new denial is the next missing permission.

### 6.5 Web servers and reverse proxy

A web server listens on a port, maps URL paths to files or to another service, and sends responses. A reverse proxy accepts requests and forwards them to a backend (often only on 127.0.0.1) and returns the answer.

```bash
sudo dnf install -y nginx
sudo systemctl enable --now nginx
sudo nginx -t && sudo systemctl reload nginx
sudo firewall-cmd --permanent --add-service=http && sudo firewall-cmd --reload
curl -I http://localhost/
```

Paths: config /etc/nginx/nginx.conf and /etc/nginx/conf.d/\*.conf; default content /usr/share/nginx/html; logs /var/log/nginx/access.log and error.log (the error log answers most questions). Typical `location` block for a backend app on port 3000 at path /app/:

```nginx
server {
    listen 80;
    location /app/ {
        proxy_pass http://127.0.0.1:3000/;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

The trailing slash in `proxy_pass http://127.0.0.1:3000/;` strips the `/app/` prefix before forwarding.

| Symptom | Likely cause |
| --- | --- |
| 502 Bad Gateway | Backend not running or wrong port; check `ss -tlnp` |
| 403 Forbidden | File permissions, missing index file, or SELinux label |
| 404 Not Found | Wrong path, wrong root, or wrong proxy\_pass slash |
| 13: Permission denied in error.log while connecting upstream | SELinux boolean `httpd_can_network_connect` |
| nginx fails to start: address already in use | The default server or another service already uses port 80 |
| Works locally but not from another machine | Firewall or the app bound to 127.0.0.1 |
| Config change has no effect | Did not reload after `nginx -t` |

### 6.6 Containers

A container is a normal process isolated with kernel features (namespaces and cgroups), running from an image. It uses the host kernel, so it starts in seconds and is much lighter than a VM, which emulates hardware and runs its own kernel. An image is the read-only template; a container is a running (or stopped) instance of it.

```bash
podman search NAME ; podman pull docker.io/library/nginx
podman images
podman run -d --name web -p 127.0.0.1:8081:80 IMAGE      # -d background, -p host:container ports
podman ps ; podman ps -a                                  # running / all
podman logs web ; podman exec -it web sh
podman stop web ; podman start web ; podman rm web ; podman rmi IMAGE
podman build -t myimg .                                   # needs a Containerfile in the folder
podman system prune -a                                    # remove unused images, containers
```

Port mapping `127.0.0.1:3000:3000` means only this machine can reach host port 3000, ideal behind a reverse proxy. Add `-v /host/dir:/data:Z` to mount a folder (the `:Z` fixes the SELinux label). `-e NAME=value` passes an environment variable. Docker and Podman use the same syntax; Podman can run without root and has no central daemon. Compose files describe several containers together; Kubernetes runs many containers across machines.

Likely causes: container exits right away (`podman logs`), port already in use (`ss -tlnp`), name already taken (`podman rm NAME`), image not found (check the registry name), permission denied on a mounted folder (SELinux `:Z`, or file ownership), container not reachable (wrong port mapping or firewall).

## Chapter 7: Mock tasks, study plan and exam-day checklist

### 7.1 Thirty mock tasks (cover the Solution column, try, then compare)

Do these on a VM, in order, and time each one. Target: under 4 minutes each.

| # | Task | Solution | Check |
| --- | --- | --- | --- |
| 1 | Create group `ops` and user `kim` (with home) in it | `groupadd ops ; useradd -m -G ops kim` | `id kim` |
| 2 | Give group `ops` passwordless sudo for everything | `echo '%ops ALL=(ALL) NOPASSWD: ALL' , then sudo tee /etc/sudoers.d/ops` | `sudo visudo -c ; sudo -l -U kim` |
| 3 | Lock kim's account and set its shell to nologin | `usermod -L -s /sbin/nologin kim` | `passwd -S kim ; getent passwd kim` |
| 4 | Make `/srv/team` group-owned by `ops`, group-writable, new files inherit group | `mkdir /srv/team ; chgrp ops /srv/team ; chmod 2770 /srv/team` | `ls -ld /srv/team` shows `drwxrws---` |
| 5 | Give user `lee` read-only on `/srv/team/doc.txt` using an ACL | `setfacl -m u:lee:r /srv/team/doc.txt` | `getfacl /srv/team/doc.txt` |
| 6 | Set file owner to `kim`, group `ops`, mode owner rw, group r, others none | `chown kim:ops f ; chmod 640 f` | `ls -l f` |
| 7 | List all setuid files under /usr | `find /usr -type f -perm -4000` | output lists passwd, sudo, etc. |
| 8 | Find files in /etc modified in the last 2 days | `find /etc -type f -mtime -2` | list is plausible |
| 9 | Find directories directly under /var named with `log` | `find /var -maxdepth 1 -type d -name '*log*'` | `/var/log` appears |
| 10 | Find files over 1 MiB in /usr excluding /usr/local | `find /usr -path /usr/local -prune -o -type f -size +1048575c -print` | no /usr/local paths |
| 11 | Crontab: every weekday at 06:45 run `/usr/local/bin/backup.sh` | `45 6 * * 1-5 /usr/local/bin/backup.sh` | `crontab -l` |
| 12 | Anacron: daily, 10 min delay, id `cleanup` | `1 10 cleanup /usr/local/bin/clean.sh` in /etc/anacrontab | file has 4 fields |
| 13 | Script: print how many arguments it got and exit 2 if none | `[[ $# -eq 0 ]] && exit 2 ; echo $#` | `./s.sh ; echo $?` |
| 14 | Script: for each file in a dir print name and size | `for f in "$1"/*; do echo "$f $(stat -c %s "$f")"; done` | run it |
| 15 | Start `sleep 2h` at nice 5 and change it to 12 | `nice -n 5 sleep 2h & ; renice -n 12 -p $!` | `ps -o pid,ni,cmd -p PID` |
| 16 | Stop a process, then resume it | `kill -STOP PID ; kill -CONT PID` | `ps -o stat -p PID` |
| 17 | Report the cwd and executable of PID 1234 | `readlink /proc/1234/cwd ; readlink /proc/1234/exe` | prints paths |
| 18 | Create service `hello` that runs a script and restarts on failure | unit file with ExecStart and Restart=on-failure, `daemon-reload`, `enable --now` | `systemctl status hello` |
| 19 | Create a timer that runs a service every 5 min | `.timer` with `OnCalendar=*:0/5`, `enable --now x.timer` | `systemctl list-timers` |
| 20 | A service fails: find why | `systemctl status X ; journalctl -xeu X ; systemctl cat X` | fix, `daemon-reload`, `restart` |
| 21 | Configure NTP to use `2.pool.ntp.org` | `pool 2.pool.ntp.org iburst` in /etc/chrony.conf, restart chronyd | `chronyc sources` shows it |
| 22 | Rotate /var/log/app/app.log weekly, keep 4, compress, ignore if missing | logrotate block with those directives | `logrotate -d FILE` |
| 23 | Send all `local3` messages to /var/log/l3.log | rsyslog.d file `local3.*  /var/log/l3.log`, `rsyslogd -N1`, restart | `logger -p local3.info hi ; tail /var/log/l3.log` |
| 24 | Count failed SSH logins per IP | `journalctl -u sshd`, grep, sort, uniq -c (section 1.4) | table of counts |
| 25 | Block 10.0.0.5 from port 9000, silently | rich rule with `drop` | `firewall-cmd --list-rich-rules` |
| 26 | Forward port 81 to 8081 permanently | `--permanent --add-forward-port=port=81:proto=tcp:toport=8081`, `--reload` | `firewall-cmd --list-forward-ports` |
| 27 | Disable root SSH login safely | drop-in `PermitRootLogin no`, `sshd -t`, reload | `sshd -T`, then grep permitrootlogin |
| 28 | Archive /etc/ssh as tar.gz in /tmp and list it | `tar -czf /tmp/ssh.tar.gz /etc/ssh ; tar -tzf /tmp/ssh.tar.gz` | listing appears |
| 29 | Repair a package whose binary is broken | `rpm -qf $(which X) ; rpm -V PKG ; dnf reinstall PKG` | command works |
| 30 | Add a 6 GiB LVM volume, mount at /data persistently | parted, pvcreate, vgcreate, lvcreate, mkfs.ext4, fstab, `mount -a` | `findmnt /data`, reboot test |

Extra challenge tasks: unpack the initramfs; write a policy module for a denied service; add `ipv6.disable=1` and verify after reboot; put a container behind nginx at `/app/`; make a noarch RPM with a service and timer.

### 7.2 A study plan (adapt to the days you have)

| Block | What to do | Done when |
| --- | --- | --- |
| 1 | Chapter 1 and Bank 1 + 2 from START HERE. Type every command. Mock tasks 1 to 6. | You can add a user, set sudo, chmod, chown and setfacl without looking |
| 2 | Bank 3 and chapter 2.7 (`find`). Mock tasks 7 to 10. | You can write all five week-4 find commands |
| 3 | Chapters 3 and 4.1 to 4.4. Mock tasks 11 to 20. | You can write a cron line, a small script, and fix a broken unit |
| 4 | Chapter 4.5, 4.6 and 5. Mock tasks 21 to 28. | You can do chrony, logrotate, rsyslog, rich rules, forwarding and an SSH drop-in |
| 5 | Chapter 6.1 and 6.2. Mock tasks 29 and 30. | LVM, fstab and swap work after `mount -a` |
| 6 | Chapter 6.3 to 6.6 once. Read the SELinux troubleshooting table twice. | You know the diagnosis routine even if you cannot yet do every fix |
| 7 | Do mock tasks 1 to 30 again with a timer, no guide. | You solve at least 20 within 4 minutes each |

### 7.3 Exam-day checklist

1. Arrive early, bring ID, switch off personal devices. Pick one search engine without AI features (the instructor recommends noai.duckduckgo.com) and use only that.
2. Log in, start the screen recording first, then `cd ~/exam ; tree`.
3. Read every task. Mark EASY, MEDIUM, HARD. Work the easy ones first.
4. For each task: do it, run the check, move on. Do not re-check what already passed.
5. If a task takes more than about 8 minutes, leave a note and go to the next.
6. Before any risky change (sshd, firewall, fstab, sudoers, SELinux), keep a second terminal open and test the configuration before applying.
7. Do not reset the VM (it is not allowed). Do not share answers with anyone: both people fail.
8. If the grader seems wrong, write to the instructor on Teams and keep going. He grades manually in the end.
9. In the last 15 minutes, re-run the quick checks on the earlier tasks: services still running, files in the right place, mounts and listeners still active (the grader tests the end state).
10. Leave required services, firewall rules, mounts and users in place at the end. Do not clean up what the task asked you to configure.

### 7.4 Glossary (words that appear in tasks)

| Term | Meaning |
| --- | --- |
| Daemon | A program that runs in the background, usually as a service |
| Unit | A systemd object: service, timer, mount, target |
| Target | A group of units that defines a boot state |
| PID / PPID | Process ID / parent process ID |
| UID / GID | Numeric user / group ID |
| Home directory | The user's personal folder, usually /home/NAME |
| Shell | The program that reads your commands (bash); the login shell is in /etc/passwd |
| Privilege escalation | Gaining more rights, for example with sudo or su |
| PAM | Pluggable Authentication Modules: the framework that checks logins and passwords |
| ACL | Access Control List: extra per-user or per-group permissions on a file |
| setuid / setgid / sticky | Special permission bits (4000, 2000, 1000) |
| umask | Mask removed from the default permissions of new files |
| stdin / stdout / stderr | Input, output and error streams (0, 1, 2) |
| Facility / priority | The source category and severity of a log message |
| Zone | A firewalld trust level that groups rules and interfaces |
| Rich rule | A firewalld rule with conditions (source, port) and an action |
| NAT / port forward | Rewriting where a connection is sent |
| Gateway | The router that traffic to other networks is sent to |
| Socket | One end of a network connection, or a listening port |
| Repository | A server or folder with packages and metadata for dnf |
| Dependency | Another package or library that a package needs |
| Scriptlet | A script a package runs during install or removal |
| noarch | Package without architecture-specific binaries |
| PV / VG / LV | LVM physical volume / volume group / logical volume |
| Mount point | The folder where a filesystem appears |
| UUID | A unique ID for a filesystem, stable across device renaming |
| Swap | Disk space used as extra memory |
| initramfs | Small temporary root filesystem used early in boot |
| GRUB | The bootloader that loads the kernel |
| Context / label / type | SELinux security label, and the `_t` part used by policy |
| AVC | An SELinux access denial record in the audit log |
| Boolean | A switch in the SELinux policy you can turn on or off |
| Reverse proxy | A server that forwards client requests to a backend |
| Image / container | A template / a running instance of it |

### 7.5 What to do if you are completely stuck on a task

1. Re-read the task slowly and underline every number, path and name. Many tasks hide the answer in one precise word (directly, not, at least, silently, persistent).
2. Ask what the checker can see: a file, a user, a running service, a listener, a log, a mounted disk. Make that exact thing true.
3. Search with the tool name plus what you want, for example `firewall-cmd forward port example`. Use the official man page or Red Hat documentation results first.
4. Try the smallest possible step and check it. Then the next one.
5. If still stuck after 8 minutes, move on. Partial credit and other tasks are worth more than one stubborn problem.

You only need the easy points. Go through Chapter 1, the START HERE banks and mock tasks 1 to 20 until they are automatic, and the pass mark is realistic.
