# Implementation Guide: Resolving Task 0ec812aa-60b5-4bce-b46a-0d78ed6b0d90

## Quick Start

This guide provides actionable steps to resolve the "unknown error" in the research task.

## Root Cause Categories (in probability order)

### 1. External Service Failure (35% probability)
**Symptoms**:
- Task hangs or times out
- Network connection errors in logs
- Intermittent failures

**Diagnosis Commands**:
```bash
culprit="github:chrispeterson/go-test-1775372274"
curl -v "https://api.github.com/repos/chrispeterson/go-test-1775372274"
echo "Check DNS resolution:"
nslookup api.github.com
echo "Check network connectivity:"
ping -c 5 api.github.com
```

**Fix Strategy**:
```go
// Add timeout to external calls
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()

// Implement exponential backoff retry
for attempt := 0; attempt < 3; attempt++ {
    resp, err := http.DefaultClient.Do(req.WithContext(ctx))
    if err == nil {
        break
    }
    backoff := time.Duration(math.Pow(2, float64(attempt))) * time.Second
    time.Sleep(backoff)
}
```

### 2. Resource Exhaustion (25% probability)
**Symptoms**:
- Out of memory errors
- File descriptor limit exceeded
- Slow execution

**Diagnosis Commands**:
```bash
echo "Memory status:"
free -h
ps aux --sort=-%mem | head -5

echo "File descriptor usage:"
ulimit -n
lsof | wc -l

echo "Disk usage:"
df -h
```

**Fix Strategy**:
```go
// Implement resource pooling
type Pool struct {
    maxConcurrent int
    sem           chan struct{}
}

func (p *Pool) Do(ctx context.Context, fn func() error) error {
    select {
    case p.sem <- struct{}{}:
        defer func() { <-p.sem }()
        return fn()
    case <-ctx.Done():
        return ctx.Err()
    }
}
```

### 3. Configuration Issues (20% probability)
**Symptoms**:
- Wrong environment variables
- Missing credentials
- Invalid API endpoints

**Diagnosis Commands**:
```bash
echo "Check environment:"
env | grep -i github
env | grep -i api
env | grep -i token

echo "Verify GitHub token:"
echo "Token set: $([ -n \"$GITHUB_TOKEN\" ] && echo 'YES' || echo 'NO')"
echo "Token length: $(echo -n \"$GITHUB_TOKEN\" | wc -c)"
```

**Fix Strategy**:
```go
// Validate configuration on startup
func validateConfig() error {
    required := []string{"GITHUB_TOKEN", "API_ENDPOINT", "REPO_PATH"}
    for _, key := range required {
        if os.Getenv(key) == "" {
            return fmt.Errorf("missing required env var: %s", key)
        }
    }
    return nil
}

if err := validateConfig(); err != nil {
    log.Fatal(err)
}
```

### 4. Code/Logic Errors (15% probability)
**Symptoms**:
- Panic in logs
- Assertion failures
- Unexpected behavior

**Diagnosis Commands**:
```bash
echo "Check for panics:"
grep -i "panic\|fatal\|assertion" *.log

echo "Run with race detector:"
go run -race ./...

echo "Check code coverage:"
go test -cover ./...
```

**Fix Strategy**:
```go
// Add comprehensive error handling
defer func() {
    if r := recover(); r != nil {
        log.WithField("panic", r).Error("Recovered from panic")
        // Handle gracefully
    }
}()

// Explicit error handling
if err != nil {
    log.WithError(err).WithField("context", "operation").Error("Operation failed")
    return fmt.Errorf("operation failed: %w", err)
}
```

## Step-by-Step Resolution Process

### Phase 1: Data Collection (1-2 hours)

**1.1 Gather System Metrics**
```bash
#!/bin/bash
echo "=== System Metrics ==="
echo "Kernel: $(uname -r)"
echo "Memory: $(free -h)"
echo "CPU: $(nproc) cores"
echo "Disk: $(df -h /)"
echo "Load: $(uptime)"

echo "\n=== Application Metrics ==="
echo "Go version: $(go version)"
echo "Git commit: $(git rev-parse HEAD)"
echo "Dependencies: $(go list -m all | wc -l)"
```

**1.2 Collect Error Logs**
```bash
#!/bin/bash
journalctl -u task-runner -n 500 --all > task-execution.log
grep "0ec812aa-60b5-4bce-b46a-0d78ed6b0d90" /var/log/**/*.log > error-context.log 2>/dev/null
echo "Logs collected to: task-execution.log and error-context.log"
```

**1.3 Test External Services**
```bash
#!/bin/bash
echo "Testing GitHub API..."
curl -s -w "\nStatus: %{http_code}\n" -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/user

echo "\nTesting DNS..."
dig api.github.com +short

echo "\nTesting connectivity..."
traceroute -m 10 api.github.com 2>/dev/null || echo "Traceroute unavailable"
```

### Phase 2: Reproduction (2-4 hours)

**2.1 Set Up Test Environment**
```bash
#!/bin/bash
export TASK_ID="0ec812aa-60b5-4bce-b46a-0d78ed6b0d90"
export DEBUG=1
export LOG_LEVEL=DEBUG
export TRACE=1

# Create isolated test directory
mkdir -p /tmp/task-test-$TASK_ID
cd /tmp/task-test-$TASK_ID
```

**2.2 Execute Task with Monitoring**
```bash
#!/bin/bash
# Start system monitoring in background
sar -u -r -d 1 100 > system-metrics.log &
METRICS_PID=$!

# Execute task
echo "Starting task execution..."
task-runner run-task $TASK_ID > task-output.log 2>&1
TASK_EXIT_CODE=$?

# Stop monitoring
kill $METRICS_PID

echo "Task completed with exit code: $TASK_EXIT_CODE"
if [ $TASK_EXIT_CODE -ne 0 ]; then
    echo "FAILURE: Task failed, analyzing..."
    tail -100 task-output.log
fi
```

**2.3 Capture Detailed Error Context**
```bash
#!/bin/bash
echo "Error Context Report" > error-context-report.txt
echo "==================" >> error-context-report.txt
echo "" >> error-context-report.txt

echo "Last 50 lines of output:" >> error-context-report.txt
tail -50 task-output.log >> error-context-report.txt

echo "" >> error-context-report.txt
echo "System state at failure:" >> error-context-report.txt
ps aux | head -10 >> error-context-report.txt
echo "" >> error-context-report.txt
free -h >> error-context-report.txt
echo "" >> error-context-report.txt
df -h >> error-context-report.txt
```

### Phase 3: Analysis (2-4 hours)

**3.1 Analyze Log Output**
```bash
#!/bin/bash
echo "Searching for error patterns..."
echo "=== ERROR PATTERNS ==="
grep -i "error\|fail\|fatal\|panic" task-output.log | head -20

echo "\n=== TIMEOUT PATTERNS ==="
grep -i "timeout\|timed out" task-output.log

echo "\n=== RESOURCE PATTERNS ==="
grep -i "memory\|resource\|limit\|exceed" task-output.log

echo "\n=== NETWORK PATTERNS ==="
grep -i "connection\|network\|dns\|resolve" task-output.log
```

**3.2 Compare with Successful Runs**
```bash
#!/bin/bash
echo "Comparing with baseline..."

# Run a simple health check task
task-runner run-task health-check > baseline.log 2>&1

echo "Differences:"
diff -u baseline.log task-output.log | head -50
```

**3.3 Determine Root Cause**
```bash
#!/bin/bash
echo "Root Cause Determination" > root-cause-analysis.txt

if grep -q "timeout\|timed out" task-output.log; then
    echo "LIKELY CAUSE: External Service Timeout" >> root-cause-analysis.txt
    echo "ACTION: Increase timeout, check network connectivity" >> root-cause-analysis.txt
elif grep -q "memory\|OutOfMemory" task-output.log; then
    echo "LIKELY CAUSE: Memory Exhaustion" >> root-cause-analysis.txt
    echo "ACTION: Optimize memory usage, increase heap" >> root-cause-analysis.txt
elif grep -q "401\|403\|Unauthorized" task-output.log; then
    echo "LIKELY CAUSE: Authentication Failure" >> root-cause-analysis.txt
    echo "ACTION: Check credentials, verify token" >> root-cause-analysis.txt
else
    echo "LIKELY CAUSE: Unknown (requires deeper investigation)" >> root-cause-analysis.txt
    echo "ACTION: Enable debug tracing, check system logs" >> root-cause-analysis.txt
fi

cat root-cause-analysis.txt
```

### Phase 4: Fix Implementation (4-8 hours)

Based on identified root cause, implement appropriate fix from categories above.

## Testing After Fix

### Unit Tests
```bash
go test -v -race -timeout 30s ./...
go test -cover -coverprofile=coverage.out ./...
go tool cover -html=coverage.out
```

### Integration Tests
```bash
#!/bin/bash
echo "Running integration tests..."
export INTEGRATION_TEST=true
go test -v -integration ./tests/integration/...
```

### Smoke Test
```bash
#!/bin/bash
echo "Running smoke tests..."
for i in {1..5}; do
    echo "Iteration $i..."
    task-runner run-task 0ec812aa-60b5-4bce-b46a-0d78ed6b0d90
    if [ $? -ne 0 ]; then
        echo "FAILED on iteration $i"
        exit 1
    fi
    sleep 5
done
echo "All smoke tests passed!"
```

## Success Verification

- [ ] Task completes without errors
- [ ] Documentation generated successfully
- [ ] No timeout or resource exhaustion
- [ ] All assertions pass
- [ ] Logs show clean execution
- [ ] Performance metrics within bounds

## Escalation Contacts

- **Tier 1**: Development Team - Initial investigation
- **Tier 2**: DevOps/SRE Team - Infrastructure issues
- **Tier 3**: Platform Team - Framework issues
- **Tier 4**: Architecture Team - Design issues

## Additional Resources

- [GitHub API Documentation](https://docs.github.com/en/rest)
- [Go Error Handling Best Practices](https://golang.org/doc/effective_go#errors)
- [Linux Performance Analysis](https://www.brendangregg.com/linuxperf.html)
- [Task Runner Documentation](https://docs.example.com/task-runner)

---

**Version**: 1.0
**Last Updated**: 2024
**Status**: Ready for Implementation
