# Diagnostic Procedures - Task Failure Investigation

## Quick Diagnostics (5 minutes)

### Step 1: Check System Resources
```bash
#!/bin/bash
echo "=== Memory Usage ==="
free -h
echo ""
echo "=== Disk Usage ==="
df -h
echo ""
echo "=== Top Processes ==="
ps aux --sort=-%mem | head -10
echo ""
echo "=== Load Average ==="
uptime
```

**Expected Output**:
- Free memory > 100MB
- Disk usage < 90%
- No obvious resource hogs

**If Problem Found**:
- Out of memory: Kill unused processes, increase limits
- Disk full: Clean old logs, archives
- High load: Wait or restart services

### Step 2: Check Network Connectivity
```bash
#!/bin/bash
echo "=== DNS Resolution ==="
nslookup api.github.com
echo ""
echo "=== HTTP Connectivity ==="
curl -I https://api.github.com
echo ""
echo "=== Ping Test ==="
ping -c 3 api.github.com
```

**Expected Output**:
- DNS resolves successfully
- HTTP 200 response
- Ping responses received

**If Problem Found**:
- DNS fails: Check /etc/resolv.conf
- HTTP fails: Check firewall, proxy
- Ping fails: Check network interface

### Step 3: Check Configuration
```bash
#!/bin/bash
echo "=== Environment Variables ==="
env | grep -E "GITHUB|API|TASK" | sort
echo ""
echo "=== GitHub Token Status ==="
if [ -z "$GITHUB_TOKEN" ]; then
  echo "GITHUB_TOKEN is NOT set"
else
  echo "GITHUB_TOKEN is set (length: ${#GITHUB_TOKEN})"
fi
echo ""
echo "=== API Endpoint ==="
echo "API_ENDPOINT: ${API_ENDPOINT:-Not set}"
```

**Expected Output**:
- GITHUB_TOKEN is set
- API_ENDPOINT is configured
- All required variables present

**If Problem Found**:
- Missing variables: Set in .env or shell
- Invalid token: Regenerate from GitHub
- Wrong endpoint: Check configuration

---

## Detailed Diagnostics (30 minutes)

### Step 4: Collect Task Execution Logs
```bash
#!/bin/bash
echo "=== Recent Task Logs ==="
journalctl -u task-runner -n 100 --no-pager
echo ""
echo "=== Task-Specific Logs ==="
grep "0ec812aa-60b5-4bce-b46a-0d78ed6b0d90" /var/log/*.log 2>/dev/null || echo "No task-specific logs found"
echo ""
echo "=== Application Logs ==="
tail -100 /var/log/application.log 2>/dev/null || echo "No application logs found"
echo ""
echo "=== System Logs ==="
dmesg | tail -50
```

**Analysis**:
- Look for error patterns
- Check timestamps for correlation
- Identify error messages
- Note warning signs

**Common Patterns**:
```
Timeout errors: Connection took too long
Auth errors: Invalid token or credentials
Resource errors: Out of memory, file descriptors
Network errors: Connection refused, timeout
```

### Step 5: Network Packet Analysis
```bash
#!/bin/bash
echo "=== Established Connections ==="
ss -atun | grep ESTAB
echo ""
echo "=== Listening Ports ==="
ss -tlnp
echo ""
echo "=== Network Statistics ==="
netstat -s | head -20
echo ""
echo "=== DNS Queries ==="
dig @8.8.8.8 api.github.com +trace
```

**Analysis**:
- Verify connections to expected hosts
- Check for connection timeouts
- Monitor for retry patterns
- Analyze DNS resolution

### Step 6: File Descriptor Analysis
```bash
#!/bin/bash
echo "=== File Descriptor Limits ==="
ulimit -a
echo ""
echo "=== Open Files Count ==="
lsof | wc -l
echo ""
echo "=== Open Files by Process ==="
lsof -p $(pgrep task-runner) 2>/dev/null || echo "No task-runner process found"
echo ""
echo "=== Socket Connections ==="
lsof -i -P -n | grep ESTABLISHED
```

**Analysis**:
- File descriptors near limit?
- Too many open files?
- Connections not closed?
- Resource leak indicators?

---

## Advanced Diagnostics (1-2 hours)

### Step 7: Code-Level Tracing
```bash
#!/bin/bash

# Set environment for tracing
export LOG_LEVEL=DEBUG
export TRACE=1
export RUST_BACKTRACE=1  # If Rust app

# Run with strace for system call analysis
strace -f -e trace=network,file,process -o strace.log \
  task-runner run-task 0ec812aa-60b5-4bce-b46a-0d78ed6b0d90 2>&1 | tee task.log

# Analyze results
echo "=== Error Summary ==="
grep -i "error\|failed\|exception" task.log | head -20
echo ""
echo "=== System Calls to api.github.com ==="
grep "api.github.com" strace.log | head -20
```

**Analysis**:
- Which system call failed?
- What was the errno?
- Which function called it?
- What was the parameter?

### Step 8: Network Packet Capture
```bash
#!/bin/bash

# Start packet capture
sudo tcpdump -i any -w capture.pcap port 443 &
TCPDUMP_PID=$!

# Run the task
export DEBUG=1
task-runner run-task 0ec812aa-60b5-4bce-b46a-0d78ed6b0d90

# Stop packet capture
kill $TCPDUMP_PID

# Analyze capture
echo "=== HTTPS Handshake Issues ==="
tcpdump -r capture.pcap -A | grep -i "ssl\|tls\|certificate"
echo ""
echo "=== TCP Resets ==="
tcpdump -r capture.pcap "tcp[tcpflags] & tcp-rst != 0"
echo ""
echo "=== Timeouts ==="
tcpdump -r capture.pcap "tcp[tcpflags] & tcp-fin != 0"
```

**Analysis**:
- TLS handshake failures?
- TCP resets from server?
- Connection timeouts?
- Data corruption?

### Step 9: Memory Profiling
```bash
#!/bin/bash

# For Go applications
if command -v go &> /dev/null; then
  # Build with pprof
  go build -o app .
  
  # Run with profiling
  export GODEBUG=gctrace=1
  ./app 2>&1 | tee pprof.log
fi

# Analyze heap
echo "=== Memory Allocations ==="
grep "gc" pprof.log | tail -20
```

**Analysis**:
- Growing memory usage?
- Garbage collection pauses?
- Heap fragmentation?
- Memory leak indicators?

### Step 10: Database Connection Analysis
```bash
#!/bin/bash

echo "=== Database Connections ==="
lsof -i :5432 2>/dev/null || echo "No PostgreSQL connections"
echo ""
echo "=== Connection Pool Status ==="
ps aux | grep postgres
echo ""
echo "=== Active Queries ==="
psql -U postgres -c "SELECT pid, usename, query_start, query FROM pg_stat_activity;" 2>/dev/null || echo "Cannot access database"
```

---

## Automated Diagnostic Script

```bash
#!/bin/bash
# comprehensive-diagnostics.sh

set -e

DIAGNOSTIC_DIR="diagnostics_$(date +%Y%m%d_%H%M%S)"
mkdir -p "$DIAGNOSTIC_DIR"

echo "Collecting diagnostics to $DIAGNOSTIC_DIR"

# System Info
echo "Collecting system information..."
uname -a > "$DIAGNOSTIC_DIR/system.txt"
free -h >> "$DIAGNOSTIC_DIR/system.txt"
df -h >> "$DIAGNOSTIC_DIR/system.txt"
ps aux >> "$DIAGNOSTIC_DIR/processes.txt"

# Network Info
echo "Collecting network information..."
ss -atun > "$DIAGNOSTIC_DIR/network.txt"
netstat -s >> "$DIAGNOSTIC_DIR/network.txt"
ipaddr show >> "$DIAGNOSTIC_DIR/ip_config.txt" 2>/dev/null || true

# Logs
echo "Collecting logs..."
journalctl -u task-runner -n 500 > "$DIAGNOSTIC_DIR/task_logs.txt" 2>/dev/null || true
tail -500 /var/log/syslog > "$DIAGNOSTIC_DIR/syslog.txt" 2>/dev/null || true

# Configuration
echo "Collecting configuration..."
env > "$DIAGNOSTIC_DIR/environment.txt"
ps aux | grep task-runner > "$DIAGNOSTIC_DIR/task_process.txt" || true

# File Descriptors
echo "Collecting file descriptor info..."
ulimit -a > "$DIAGNOSTIC_DIR/limits.txt"
lsof | wc -l >> "$DIAGNOSTIC_DIR/limits.txt"
lsof -p $(pgrep task-runner) > "$DIAGNOSTIC_DIR/open_files.txt" 2>/dev/null || true

echo "Diagnostics complete. Results in $DIAGNOSTIC_DIR"
echo "Archive for upload:"
tar czf "${DIAGNOSTIC_DIR}.tar.gz" "$DIAGNOSTIC_DIR"
echo "Created: ${DIAGNOSTIC_DIR}.tar.gz"
```

---

## Interpretation Guide

### Error Message Mapping

| Error | Cause | Solution |
|-------|-------|----------|
| "Connection refused" | Service not running | Check service status |
| "Connection timeout" | Network slow/blocked | Check firewall |
| "Unauthorized (401)" | Invalid credentials | Check auth token |
| "Forbidden (403)" | Insufficient permissions | Check token scopes |
| "Not Found (404)" | Wrong endpoint/path | Check URL configuration |
| "Too many open files" | File descriptor limit | Increase ulimit |
| "Out of memory" | Insufficient RAM | Increase memory limit |
| "No space left" | Disk full | Clean up disk space |

### Decision Tree

```
Task Failed (Unknown Error)
├─ Check System Resources
│  ├─ Out of Memory? → Increase limits
│  ├─ Disk Full? → Clean disk
│  └─ High Load? → Restart/wait
├─ Check Network
│  ├─ No DNS? → Fix DNS
│  ├─ No Connection? → Check firewall
│  └─ High Latency? → Check network
├─ Check Configuration
│  ├─ Missing Token? → Set GITHUB_TOKEN
│  ├─ Wrong Endpoint? → Fix API_ENDPOINT
│  └─ Missing Vars? → Set all required env
└─ Check Logs
   ├─ Timeouts? → Increase timeout value
   ├─ Auth failures? → Regenerate token
   └─ Other? → Review error pattern
```

---

## Next Steps After Diagnosis

1. **Document findings**: Create ROOT_CAUSE.md
2. **Implement fix**: Apply appropriate solution
3. **Test fix**: Verify task completes successfully
4. **Monitor**: Watch for recurrence
5. **Prevent**: Add monitoring/alerts

