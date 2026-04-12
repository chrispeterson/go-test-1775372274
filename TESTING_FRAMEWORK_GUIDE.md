# Handler Test Framework Baseline Guide

## Overview

This guide establishes the baseline testing framework for HTTP handlers in this project, clarifying all testing dependencies and patterns.

## Testing Dependencies

### Required Dependencies

```go
// testify/assert - for assertions
import "github.com/stretchr/testify/assert"

// testify/require - for fatal assertions
import "github.com/stretchr/testify/require"

// Go standard library testing
import "testing"

// Go standard library for HTTP testing
import "net/http"
import "net/http/httptest"
```

### Dependency Installation

```bash
go get github.com/stretchr/testify@v1.8.4
```

### Add to go.mod

```
require github.com/stretchr/testify v1.8.4
```

## Project Testing Conventions

This project follows these testing conventions:

### 1. Test File Organization
- Test files use `*_test.go` suffix
- Test files live next to source code
- One test file per source file

**Example Structure**:
```
Internal/
├── handlers/
│   ├── health.go
│   ├── health_test.go
│   ├── echo.go
│   └── echo_test.go
└── middleware/
    ├── logging.go
    └── logging_test.go
```

### 2. Test Assertions

Use `testify/assert` for non-fatal checks:

```go
func TestHealthHandler(t *testing.T) {
    // Assertions don't stop test on failure
    assert.Equal(t, http.StatusOK, resp.StatusCode)
    assert.Contains(t, resp.Body, "healthy")
}
```

Use `testify/require` for fatal checks:

```go
func TestHealthHandler(t *testing.T) {
    // Require stops test on failure
    require.NoError(t, err)
    require.NotNil(t, resp)
}
```

### 3. HTTP Handler Testing Pattern

```go
func TestHealthHandler(t *testing.T) {
    // Create HTTP request
    req, err := http.NewRequest("GET", "/health", nil)
    require.NoError(t, err)
    
    // Create response recorder
    w := httptest.NewRecorder()
    
    // Call handler
    HealthHandler(w, req)
    
    // Assert response
    assert.Equal(t, http.StatusOK, w.Code)
    assert.Contains(t, w.Body.String(), "healthy")
}
```

### 4. Hand-Written Mocks (No mockgen)

Write mocks by hand instead of using code generation:

```go
// MockDB is a hand-written mock
type MockDB struct {
    GetUserFunc func(ctx context.Context, id string) (*User, error)
    getUserCalls []GetUserCall
}

type GetUserCall struct {
    ctx context.Context
    id  string
}

func (m *MockDB) GetUser(ctx context.Context, id string) (*User, error) {
    m.getUserCalls = append(m.getUserCalls, GetUserCall{ctx, id})
    return m.GetUserFunc(ctx, id)
}

// Usage in tests
func TestWithDatabase(t *testing.T) {
    mockDB := &MockDB{
        GetUserFunc: func(ctx context.Context, id string) (*User, error) {
            return &User{ID: id, Name: "Test"}, nil
        },
    }
    
    // Use mockDB in handler...
    
    // Verify calls
    assert.Len(t, mockDB.getUserCalls, 1)
}
```

### 5. Validation Tests with Nil Pool

Test HTTP layer without database:

```go
func TestHealthHandlerValidation(t *testing.T) {
    // No database setup needed
    req, _ := http.NewRequest("GET", "/health", nil)
    w := httptest.NewRecorder()
    
    // Test handler logic in isolation
    HealthHandler(w, req)
    
    assert.Equal(t, http.StatusOK, w.Code)
}
```

### 6. Integration Tests with baseURL Injection

Test with base URL injection pattern:

```go
func TestAPIIntegration(t *testing.T) {
    // Start test server
    server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        HealthHandler(w, r)
    }))
    defer server.Close()
    
    // Use server.URL as baseURL
    baseURL := server.URL
    
    // Test against baseURL
    resp, err := http.Get(baseURL + "/health")
    require.NoError(t, err)
    assert.Equal(t, http.StatusOK, resp.StatusCode)
}
```

### 7. Race Detector in Tests

For concurrent code, use atomic.Bool for shared state:

```go
import "sync/atomic"

func TestConcurrentHandlers(t *testing.T) {
    var handlerCalled atomic.Bool
    
    // Create test server
    server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        handlerCalled.Store(true)
        w.WriteHeader(http.StatusOK)
    }))
    defer server.Close()
    
    // Make concurrent requests
    for i := 0; i < 10; i++ {
        go func() {
            http.Get(server.URL)
        }()
    }
    
    // Run with: go test -race ./...
}
```

### 8. Error Checking Pattern

Always handle all returns, even in tests:

```go
// Good: handle all returns
_, err := someFunction()
assert.NoError(t, err)

// Also acceptable for unused values
_, _ = someFunction() // explicitly ignored

// Use errcheck tool: go install github.com/kisielk/errcheck@latest
// Then: errcheck ./...
```

## Test Execution

### Run All Tests

```bash
go test ./...
```

### Run with Coverage

```bash
go test -cover ./...
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out
```

### Run with Race Detector

```bash
go test -race ./...
```

### Run Specific Test

```bash
go test -run TestHealthHandler ./internal/handlers
```

### Run with Verbose Output

```bash
go test -v ./...
```

### Run Benchmarks

```bash
go test -bench=. ./...
go test -benchmem ./...
```

## Coverage Targets

- **Minimum coverage**: 70%
- **Target coverage**: 80%+
- **Critical paths**: 100%

Verify coverage:

```bash
go test -coverprofile=coverage.out ./...
go tool cover -func=coverage.out | tail -1
```

## Example: Complete Handler Test

```go
package handlers

import (
    "net/http"
    "net/http/httptest"
    "testing"

    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/require"
)

func TestHealthHandler(t *testing.T) {
    tests := []struct {
        name           string
        method         string
        expectedStatus int
        expectedBody   string
    }{
        {
            name:           "GET /health returns OK",
            method:         "GET",
            expectedStatus: http.StatusOK,
            expectedBody:   "healthy",
        },
        {
            name:           "POST /health returns method not allowed",
            method:         "POST",
            expectedStatus: http.StatusMethodNotAllowed,
            expectedBody:   "",
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            // Setup
            req, err := http.NewRequest(tt.method, "/health", nil)
            require.NoError(t, err)

            w := httptest.NewRecorder()

            // Execute
            HealthHandler(w, req)

            // Assert
            assert.Equal(t, tt.expectedStatus, w.Code)
            if tt.expectedBody != "" {
                assert.Contains(t, w.Body.String(), tt.expectedBody)
            }
        })
    }
}

func TestHealthHandlerConcurrent(t *testing.T) {
    req, _ := http.NewRequest("GET", "/health", nil)

    // Run with -race detector
    for i := 0; i < 100; i++ {
        go func() {
            w := httptest.NewRecorder()
            HealthHandler(w, req)
            assert.Equal(t, http.StatusOK, w.Code)
        }()
    }
}
```

## Testing Best Practices

1. **One assertion per test** (or use table-driven tests)
2. **Use descriptive test names** that explain what is being tested
3. **Arrange-Act-Assert** pattern
4. **Use require for setup**, assert for validation
5. **Test error cases** as well as happy path
6. **Use table-driven tests** for multiple scenarios
7. **Keep tests simple** and focused
8. **Use mocks for external services**
9. **Test edge cases** and boundary conditions
10. **Document complex test logic** with comments

## Continuous Integration

All tests must pass before merging:

```yaml
# GitHub Actions example
name: Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-go@v2
        with:
          go-version: 1.21
      - run: go test -race -cover ./...
      - run: go tool cover -html=coverage.out
```

## Troubleshooting

### Tests hang
- Check for deadlocks
- Use timeout: `go test -timeout 30s ./...`
- Check for infinite loops

### Race detector failures
- Use atomic operations for shared state
- Add proper synchronization (mutexes)
- Use channels for communication

### Coverage gaps
- Identify untested code: `go tool cover -html=coverage.out`
- Add tests for error paths
- Test edge cases

## Further Reading

- [Go Testing Package](https://golang.org/pkg/testing/)
- [Testify Documentation](https://github.com/stretchr/testify)
- [HTTP Test Package](https://golang.org/pkg/net/http/httptest/)
- [Go Testing Best Practices](https://golang.org/doc/effective_go#testing)
