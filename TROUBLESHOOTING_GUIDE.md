# Troubleshooting Guide: Task 0ec812aa-60b5-4bce-b46a-0d78ed6b0d90

## Quick Diagnosis Flowchart

```
Task Failed with "unknown error"
        ↓
    START HERE
        ↓
┌─────────────────────────────────┐
│ Check System Resources          │
│ • Memory: free -h               │
│ • Disk: df -h                   │
│ • Load: uptime                  │
└─────────┬───────────────────────┘
          ↓
     Resources OK?
     ├─ NO → Go to "Resource Exhaustion" section
     └─ YES → Continue
          ↓
┌─────────────────────────────────┐
│ Check Network Connectivity      │
│ • curl https://api.github.com   │
│ • nslookup api.github.com       │
│ • ping api.github.com           │
└─────────┬───────────────────────┘
          ↓
     Network OK?
     ├─ NO → Go to "Network Issues" section
     └─ YES → Continue
          ↓
┌─────────────────────────────────┐
│ Check Configuration             │
│ • echo $GITHUB_TOKEN            │
│ • cat ~/.github/config          │
│ • env | grep -i github          │
└─────────┬───────────────────────┘
          ↓
     Config OK?
     ├─ NO → Go to "Configuration Issues" section
     └─ YES → Continue
          ↓
┌─────────────────────────────────┐
│ Review Application Logs         │
│ • journalctl -u task-runner     │
│ • grep "ERROR\|FATAL" *.log     │
│ • tail -f /var/log/task-*.log   │
└─────────┬───────────────────────┘
          ↓
     Errors Found?
     ├─ YES → Go to "Log Analysis" section
     └─ NO → Go to "Advanced Debugging" section
```

---

## Section 1: Resource Exhaustion

### Memory Exhaustion

**Symptoms**:
- `free -h` shows < 100MB available
- `ps aux` shows task process using >80% memory
- `/var/log/syslog` contains "Out of memory"

**Quick Fix**:
```bash
# Check current memory usage
free -h
ps aux --sort=-%mem | head -10

# Identify memory hogs
top -b -n 1 | head -20

# If task process is hung
kill -9 <task_pid>

# Clear caches safely
sync && echo 3 > /proc/sys/vm/drop_caches

# Check for memory leaks
valgrind --leak-check=full --show-leak-kinds=all <task_binary>
```

**Resolution**:
1. Increase system memory allocation
2. Optimize task code for memory efficiency
3. Implement streaming instead of loading entire files
4. Add memory limits to prevent runaway processes

### File Descriptor Exhaustion

**Symptoms**:
- Error: "Too many open files"
- `lsof | wc -l` approaches system limit
- Task cannot open new files or connections

**Quick Fix**:
```bash
# Check current limits
ulimit -n
ulimit -a

# Find process with most open files
lsof | cut -d' ' -f1 | sort | uniq -c | sort -rn | head

# Check specific process
lsof -p <pid> | wc -l

# List open files for task
lsof -p <task_pid> | head -20
```

**Resolution**:
1. Increase file descriptor limit: `ulimit -n 65536`
2. Ensure proper file handle cleanup in code
3. Use connection pooling for database connections
4. Implement resource cleanup with defer statements

### Disk Space Exhaustion

**Symptoms**:
- `df -h` shows 100% usage
- Write operations failing with "No space left"
- Logs not rotating properly

**Quick Fix**:
```bash
# Check disk usage
df -h

# Find largest directories
du -sh /* | sort -rh | head -10

# Find large log files
find /var/log -type f -size +100M

# Clean old logs
rm -f /var/log/task-runner-*.log.*.gz

# Archive old logs
gzip /var/log/task-runner-*.log
```

**Resolution**:
1. Implement log rotation (logrotate)
2. Clean up temporary files regularly
3. Monitor disk usage with alerts
4. Increase disk allocation in production

---

## Section 2: Network Issues

### DNS Resolution Failures

**Symptoms**:
- `nslookup api.github.com` fails
- Logs show "Name or service not known"
- Cannot connect to external services

**Quick Fix**:
```bash
# Test DNS resolution
nslookup api.github.com
dig api.github.com +short
host api.github.com

# Check system DNS configuration
cat /etc/resolv.conf

# Test alternative DNS
nslookup -server 8.8.8.8 api.github.com

# Flush DNS cache
sudo systemctl restart systemd-resolved
```

**Resolution**:
1. Update `/etc/resolv.conf` with reliable DNS servers
2. Configure fallback DNS servers
3. Implement DNS retry logic in code
4. Use Docker/Kubernetes DNS services

### Connection Timeout

**Symptoms**:
- `curl https://api.github.com` times out
- Logs show "Connection timed out" after 30+ seconds
- Network latency is high

**Quick Fix**:
```bash
# Test connectivity with timeout
curl -m 10 -v https://api.github.com

# Check network path
mtr -r -c 20 api.github.com

# Test from different network
sssh different_host "curl https://api.github.com"

# Increase timeout temporarily
export CURL_TIMEOUT=60
```

**Resolution**:
1. Increase HTTP timeout settings
2. Implement exponential backoff for retries
3. Check network firewall rules
4. Optimize network configuration

### SSL/TLS Certificate Issues

**Symptoms**:
- "SSL certificate problem" errors
- "certificate verify failed"
- Handshake failures in logs

**Quick Fix**:
```bash
# Test SSL connection
openssl s_client -connect api.github.com:443

# Check certificate validity
curl -v --insecure https://api.github.com 2>&1 | grep -i certificate

# Update CA certificates
sudo update-ca-certificates

# Check system time (common SSL error cause)
date
timedatectl
```

**Resolution**:
1. Update system CA certificates
2. Verify system time is correct
3. Add certificate pinning if needed
4. Update certificate bundle in container images

---

## Section 3: Configuration Issues

### Missing or Invalid GitHub Token

**Symptoms**:
- 401 Unauthorized responses
- "Bad credentials" in API response
- $GITHUB_TOKEN is empty or invalid

**Quick Fix**:
```bash
# Check token
echo "Token length: $(echo $GITHUB_TOKEN | wc -c)"
echo "Token value: ${GITHUB_TOKEN:0:10}..." # Show only first 10 chars

# Validate token
curl -H "Authorization: token $GITHUB_TOKEN" https://api.github.com/user

# Check token scopes
curl -H "Authorization: token $GITHUB_TOKEN" https://api.github.com/user/repos

# Generate new token if needed
echo "Go to: https://github.com/settings/tokens"
```

**Resolution**:
1. Generate new GitHub personal access token
2. Set required scopes (repo, read:user, read:org)
3. Store token securely (not in code)
4. Implement token rotation policy

### Missing Configuration Files

**Symptoms**:
- "Config file not found" errors
- Task cannot start
- Logs show missing required settings

**Quick Fix**:
```bash
# Check configuration paths
echo "Config dir: ~/.config/task-runner"
ls -la ~/.config/task-runner/

echo "System config: /etc/task-runner/config.yaml"
sudo ls -la /etc/task-runner/

# Check environment variables
env | grep -i "task\|config"

# List required config keys
grep -r "GetConfig\|EnvVar" src/ | grep -o '"[^"]*"' | sort -u
```

**Resolution**:
1. Create configuration files with required keys
2. Use environment variables for sensitive data
3. Implement configuration validation at startup
4. Document all required configuration options

---

## Section 4: Log Analysis

### How to Find Relevant Errors

```bash
# Search for errors by type
journalctl -u task-runner -p err
journalctl -u task-runner -p warning

# Search for specific error messages
grep -r "ERROR\|FATAL\|PANIC" /var/log/task-runner/

# Search for task ID in logs
journalctl | grep "0ec812aa-60b5-4bce-b46a-0d78ed6b0d90"

# Get logs with timestamps
journalctl -u task-runner --since "2024-01-01 00:00:00" --until "2024-01-01 01:00:00"

# Follow live logs
journalctl -u task-runner -f
```

### Common Error Patterns

```bash
# Network errors
grep -i "network\|connection\|timeout" *.log

# Memory errors
grep -i "out of memory\|allocation\|heap" *.log

# Authentication errors
grep -i "unauthorized\|forbidden\|credentials" *.log

# File errors
grep -i "file not found\|permission denied\|enoent" *.log
```

---

## Section 5: Advanced Debugging

### Enable Verbose Logging

```bash
# Set log level to DEBUG
export LOG_LEVEL=DEBUG
export RUST_LOG=debug
export RUST_BACKTRACE=1

# Run task with verbose output
task-runner run-task 0ec812aa-60b5-4bce-b46a-0d78ed6b0d90 --verbose --debug

# Redirect all output to file
task-runner run-task ... &> full-output.log
```

### Strace Analysis

```bash
# Trace system calls
strace -f -e trace=network,file -o strace.log \
  task-runner run-task 0ec812aa-60b5-4bce-b46a-0d78ed6b0d90

# Follow child processes
strace -f -p <task_pid>

# Analyze strace output
grep "open\|read\|write\|connect" strace.log | head -50
```

### GDB Debugging

```bash
# Attach to running process
sudo gdb -p <task_pid>

# Debug at crash
ulimit -c unlimited
run_task_command  # Will create core dump
gdb task-runner core

# Set breakpoints
(gdb) break main.go:42
(gdb) continue
(gdb) print variable_name
(gdb) backtrace
```

---

## Escalation Path

### Level 1: Self-Service (Try First)
- Check Quick Diagnosis Flowchart
- Review relevant section above
- Implement suggested quick fixes
- Verify resolution with task retry

### Level 2: Team Lead
- If simple fixes don't work
- Need code review or architecture input
- Contact: [team-lead]

### Level 3: On-Call Engineer
- If Level 2 cannot resolve
- Critical production issue
- Contact: [on-call-rotation]

### Level 4: Infrastructure Team
- If infrastructure/environment issue suspected
- Network, storage, or compute problems
- Contact: [infra-team]

---

## Escalation Contact Information

```
Level 1: Self-Service (Documentation)
Level 2: Team Lead - [contact-info]
Level 3: On-Call - [slack-channel] #oncall
Level 4: Infrastructure - [email]
```

---

## Checklist for Complete Diagnosis

- [ ] System resources verified (memory, disk, CPU)
- [ ] Network connectivity confirmed
- [ ] DNS resolution tested
- [ ] GitHub API accessibility verified
- [ ] GitHub token validity confirmed
- [ ] Configuration files present and valid
- [ ] Application logs reviewed
- [ ] Error patterns identified
- [ ] Root cause hypothesis formed
- [ ] Reproducibility confirmed
- [ ] Fix implemented and tested
- [ ] Documentation updated

---

**Last Updated**: 2024
**Maintained By**: DevOps Team
**Next Review**: [date]
