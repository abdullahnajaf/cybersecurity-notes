# Linux Commands for Security Work

## Navigation & files
```bash
pwd                 # current directory
ls -la              # list all files with details
cd /path            # change directory
cat file            # view file
less file           # page through file
find / -name "*.conf" 2>/dev/null   # find files by name
grep -r "pattern" . # search text recursively
```

## Permissions
```bash
ls -l               # rwxr-xr-x = owner/group/others
chmod 600 file      # owner read/write only (good for keys)
chmod +x script.sh  # make executable
chown user:group file
```

## Users & processes
```bash
whoami              # current user
id                  # user/group IDs
ps aux              # running processes
top / htop          # live process monitor
kill <pid>          # stop a process
sudo command        # run as root (use carefully)
```

## Networking
```bash
ip a                # network interfaces & IPs
ss -tulnp           # listening ports and processes
ping host           # connectivity check
curl -I https://example.com   # HTTP headers
dig example.com     # DNS lookup
netstat -an         # connections (older systems)
```

## Logs & investigation
```bash
tail -f /var/log/auth.log     # watch login attempts live
grep "Failed password" /var/log/auth.log
journalctl -u ssh             # SSH service logs (systemd)
last                          # recent logins
history                       # command history
```

## Hashing & integrity
```bash
sha256sum file.iso            # compute hash
sha256sum -c sums.txt         # verify against list
md5sum file                   # legacy only — not for security
```

---
*Practice tip: learn what "normal" looks like on your own system first — then anomalies stand out.*
