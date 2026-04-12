# Troubleshooting Guide for Task 0ec812aa-60b5-4bce-b46a-0d78ed6b0d90

## Quick Diagnosis Flowchart

```
Task Failed with Unknown Error
        │
        ├─→ Check System Resources
        │   ├─ Memory available? → YES → Continue
        │   ├─ Disk space available? → YES → Continue
        │   └─ File descriptors available? → YES → Continue
        │       └─ NO → Resource Exhaustion Issue
        │
        ├─→ Check Network Connectivity
        │   ├─ Ping api.github.com → YES → Continue
        │   ├─ DNS resolution works? → YES → Continue
        │   └─ GitHub API accessible? → YES → Continue
        │       └─ NO → Network/Connectivity Issue
        │
        ├─→ Check Authentication
        │   ├─ GITHUB_TOKEN set? → YES → Continue
        │   ├─ Token valid? → YES → Continue
        │   └─ Token not expired? → YES → Continue
        │       └─ NO → Authentication Issue
        │
        └─→ Check Configuration
            ├─ All env vars set? → YES → Continue
            ├─ Config files readable? → YES → Continue
            └─ Permissions correct? → YES → Continue
                └─ NO → Configuration Issue
```

## Diagnostic Commands by Symptom

### Symptom 1: Task Hangs or Times Out

**Root Cause**: Likely network or resource issue

**Diagnostic Steps**:
```bash
# 1. Check if process is still running
ps aux | grep task-runner
jobs -l

# 2. Test network connectivity
ping -c 5 api.github.com
curl -v --connect-timeout 5 https://api.github.com

# 3. Check for zombie processes
ps aux | grep Z

# 4. Monitor system resources
watch -n 1 'free -h && df -h | head -3'

# 5. Check for strace to see what's happening
strace -p $(pgrep -f task-runner) 2>&1 | tail -50

# 6. Check for network issues
netstat -an | grep ESTABLISHED | wc -l
ss -atun | grep CLOSE_WAIT
```

**Recovery**:
- Kill hung process: `pkill -f task-runner`
- Increase timeout: `export TASK_TIMEOUT=300`
- Retry with exponential backoff

### Symptom 2: Out of Memory Error

**Root Cause**: Insufficient memory for task execution

**Diagnostic Steps**:
```bash
# 1. Check available memory
free -h
free -m | awk '/^Mem:/ {print $3 "/" $2}'

# 2. Identify memory hogs
ps aux --sort=-%mem | head -10

# 3. Check task process memory
ps aux | grep task-runner
cat /proc/$(pgrep -f task-runner)/status | grep VmRSS

# 4. Monitor memory during execution
watch -n 1 'free -h && ps aux | grep task-runner | grep -v grep'

# 5. Check for memory leaks
valgrind --leak-check=full task-runner ...
```

**Recovery**:
- Free up memory: `sync && echo 3 > /proc/sys/vm/drop_caches`
- Kill unnecessary processes
- Increase available memory or split task
- Enable memory swap: `swapon /swapfile`

### Symptom 3: "Too many open files" Error

**Root Cause**: File descriptor limit reached

**Diagnostic Steps**:
```bash
# 1. Check current limit
ulimit -n

# 2. Check system-wide limit
cat /proc/sys/fs/file-max

# 3. Count open files for process
lsof -p $(pgrep -f task-runner) | wc -l

# 4. List all open files
lsof | grep task-runner

# 5. Check for unclosed connections
lsof | grep IPv4 | wc -l
```

**Recovery**:
- Increase limit: `ulimit -n 65536`
- Systemd service: Add `LimitNOFILE=65536` to service file
- Permanent: Edit `/etc/security/limits.conf`
- Restart task

### Symptom 4: Authentication Failed (401/403)

**Root Cause**: Invalid or missing GitHub credentials

**Diagnostic Steps**:
```bash
# 1. Check token is set
echo $GITHUB_TOKEN
echo ${GITHUB_TOKEN:0:10}...  # Show first 10 chars

# 2. Verify token format
echo $GITHUB_TOKEN | wc -c  # Should be ~41 chars for classic token

# 3. Test token validity
curl -H "Authorization: token $GITHUB_TOKEN" https://api.github.com/user

# 4. Check token permissions
curl -H "Authorization: token $GITHUB_TOKEN" https://api.github.com/user/repos

# 5. Check for special characters in token
echo $GITHUB_TOKEN | od -c | head -5
```

**Recovery**:
- Generate new token on GitHub
- Update token: `export GITHUB_TOKEN=<new-token>`
- Verify scopes (repo, read:org, etc.)
- Test connectivity

### Symptom 5: Rate Limited (429 Errors)

**Root Cause**: Too many API requests

**Diagnostic Steps**:
```bash
# 1. Check rate limit status
curl -H "Authorization: token $GITHUB_TOKEN" https://api.github.com/rate_limit | jq

# 2. Watch rate limit usage
watch -n 10 'curl -s -H "Authorization: token $GITHUB_TOKEN" https://api.github.com/rate_limit | jq .rate_limit'

# 3. Count recent requests
journalctl -u task-runner --since "1 hour ago" | grep api.github.com | wc -l

# 4. Check for concurrent executions
ps aux | grep task-runner | grep -v grep | wc -l
```

**Recovery**:
- Wait for rate limit reset (usually 1 hour)
- Implement request caching
- Add delays between requests: `sleep 1`
- Use authenticated requests (higher limits)
- Implement exponential backoff

### Symptom 6: DNS Resolution Failure

**Root Cause**: Cannot resolve api.github.com hostname

**Diagnostic Steps**:
```bash
# 1. Test DNS resolution
nslookup api.github.com
dig api.github.com
host api.github.com

# 2. Check nameserver configuration
cat /etc/resolv.conf

# 3. Try different nameserver
nslookup api.github.com 8.8.8.8

# 4. Check for DNS cache issues
sudo systemctl status systemd-resolved
sudo resolvectl status

# 5. Test IP connectivity directly
curl -v https://140.82.113.6  # GitHub IP (may vary)
```

**Recovery**:
- Update nameservers: Edit `/etc/resolv.conf`
- Restart DNS resolver: `sudo systemctl restart systemd-resolved`
- Flush DNS cache: `sudo resolvectl flush-caches`
- Test with alternate DNS: `echo nameserver 8.8.8.8 | sudo tee /etc/resolv.conf`

### Symptom 7: Disk Space Full

**Root Cause**: No space left on device

**Diagnostic Steps**:
```bash
# 1. Check disk usage
df -h
df -i  # inode usage

# 2. Find large files
du -sh /* | sort -hr
find / -type f -size +1G

# 3. Check specific directories
du -sh /tmp /var/log /var/cache /home

# 4. Find recently modified files
find / -type f -mtime -1 -size +100M
```

**Recovery**:
- Clean old logs: `find /var/log -type f -name "*.gz" -delete`
- Clear cache: `rm -rf /var/cache/*`
- Remove temp files: `rm -rf /tmp/*`
- Compress logs: `gzip /var/log/*.log`
- Archive and delete old data

## Configuration Verification Checklist

```bash
#!/bin/bash
# Configuration Verification Script

echo "=== Environment Variables ==="
echo "GITHUB_TOKEN: ${GITHUB_TOKEN:+SET}${GITHUB_TOKEN:-NOT SET}"
echo "API_ENDPOINT: $API_ENDPOINT"
echo "TASK_ID: $TASK_ID"
echo "DEBUG: $DEBUG"
echo "LOG_LEVEL: $LOG_LEVEL"

echo -e "\n=== System Resources ==="
echo "Memory: $(free -h | awk '/^Mem:/ {print $3 "/" $2}')"
echo "Disk: $(df -h / | awk 'NR==2 {print $3 "/" $2}')"
echo "CPU: $(nproc) cores"
echo "Load: $(uptime | awk -F'load average:' '{print $2}')"

echo -e "\n=== Network Connectivity ==="
echo "GitHub API: $(curl -s -o /dev/null -w '%{http_code}' https://api.github.com)"
echo "DNS: $(nslookup api.github.com 2>/dev/null | grep -c 'Address')"
echo "Gateway: $(netstat -r | grep default | wc -l)"

echo -e "\n=== Authentication ==="
token_status=$(curl -s -o /dev/null -w '%{http_code}' -H "Authorization: token $GITHUB_TOKEN" https://api.github.com/user)
echo "Token Status: $token_status"

echo -e "\n=== File Permissions ==="
echo "Config readable: $([ -r ~/.config/app ] && echo 'YES' || echo 'NO')"
echo "Log writable: $([ -w /var/log ] && echo 'YES' || echo 'NO')"
echo "Cache writable: $([ -w /var/cache ] && echo 'YES' || echo 'NO')"

echo -e "\n=== Process Status ==="
ps aux | grep task-runner | grep -v grep || echo "No task-runner process found"

echo -e "\nVerification complete."
```

## Recovery Procedures

### Procedure 1: Clean Restart
```bash
# 1. Stop task
pkill -f task-runner
sleep 2

# 2. Clean temporary files
rm -rf /tmp/task-*
rm -rf ~/.cache/task-runner

# 3. Reset environment
unset TASK_PID
unset TASK_STATUS

# 4. Restart
task-runner run-task 0ec812aa-60b5-4bce-b46a-0d78ed6b0d90 --verbose
```

### Procedure 2: Full System Reset
```bash
# 1. Stop all tasks
sudo systemctl stop task-runner

# 2. Clear all state
sudo rm -rf /var/lib/task-runner/*
sudo rm -rf /var/cache/task-runner/*

# 3. Restart service
sudo systemctl start task-runner
sudo systemctl status task-runner
```

### Procedure 3: Emergency Recovery
```bash
# 1. Kill all stuck processes
pkill -9 task-runner

# 2. Recover disk space
sudo find /tmp -type f -mtime +7 -delete
sudo journalctl --vacuum=1d

# 3. Clear caches
sync && echo 3 | sudo tee /proc/sys/vm/drop_caches

# 4. Check system health
fsck -n /
dmesg | tail -20

# 5. Restart
sudo reboot
```

## When to Escalate

Escalate to senior team if:
- [ ] Issue persists after 30 minutes of troubleshooting
- [ ] Unknown errors in logs (unclassified)
- [ ] Multiple services affected
- [ ] Data loss or corruption detected
- [ ] Security issue suspected
- [ ] Infrastructure change required

**Escalation Contact**:
- DevOps Lead: [contact]
- Platform Team: [contact]
- On-call Engineer: [contact]

## References

- GitHub API Documentation: https://docs.github.com/en/rest
- Linux System Administration: https://linux.die.net/man/
- Troubleshooting Guides: See INVESTIGATION_REPORT.md
- Recovery Procedures: See REMEDIATION_PLAN.md

---

**Last Updated**: 2024
**Version**: 1.0
**Maintainer**: DevOps Team
