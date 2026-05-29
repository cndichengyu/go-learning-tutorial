# HTTP 与 Web 服务

Go 标准库的 `net/http` 足够构建中小型 Web 服务。学习阶段先用标准库，理解 HTTP 的核心流程，再根据项目需要选择框架。

本文中的 `mux.HandleFunc("GET /path", handler)` 和 `r.PathValue("id")` 写法要求 Go 1.22 或更新版本。如果你使用更旧版本，需要手动判断 `r.Method`，或使用第三方路由库。

## 本章目标

学完本章后，你应该能：

- 使用 `net/http` 启动 HTTP 服务。
- 注册路由和 handler。
- 读取路径参数和 JSON 请求体。
- 返回 JSON 响应。
- 编写 middleware。
- 设置服务端超时。
- 实现优雅关闭。
- 使用 `httptest` 测 handler。

延伸阅读：[27-HTTP API设计与服务端工程](./27-HTTP%20API设计与服务端工程.md)

## 第一个 HTTP 服务

```go
package main

import (
	"fmt"
	"log/slog"
	"net/http"
)

func main() {
	mux := http.NewServeMux()

	mux.HandleFunc("GET /health", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintln(w, "ok")
	})

	addr := ":8080"
	slog.Info("server started", "addr", addr)
	if err := http.ListenAndServe(addr, mux); err != nil {
		slog.Error("server failed", "err", err)
	}
}
```

运行后访问：

```text
http://localhost:8080/health
```

## Handler

Handler 的核心接口：

```go
type Handler interface {
	ServeHTTP(ResponseWriter, *Request)
}
```

常用函数形式：

```go
func hello(w http.ResponseWriter, r *http.Request) {
	w.Write([]byte("hello"))
}
```

注册：

```go
mux.HandleFunc("GET /hello", hello)
```

## 路由参数

较新版本的标准库 ServeMux 支持方法和路径参数。

```go
mux.HandleFunc("GET /users/{id}", func(w http.ResponseWriter, r *http.Request) {
	id := r.PathValue("id")
	fmt.Fprintln(w, id)
})
```

## 返回 JSON

```go
func writeJSON(w http.ResponseWriter, status int, v any) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(status)
	json.NewEncoder(w).Encode(v)
}
```

使用：

```go
func getUser(w http.ResponseWriter, r *http.Request) {
	user := map[string]any{
		"id":   1,
		"name": "Alice",
	}
	writeJSON(w, http.StatusOK, user)
}
```

## 读取 JSON 请求体

```go
type CreateUserRequest struct {
	Name  string `json:"name"`
	Email string `json:"email"`
}

func createUser(w http.ResponseWriter, r *http.Request) {
	var req CreateUserRequest
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		http.Error(w, "invalid json", http.StatusBadRequest)
		return
	}

	writeJSON(w, http.StatusCreated, req)
}
```

## Middleware

middleware 包装 handler，用于日志、鉴权、恢复 panic、设置 header 等。

```go
func logging(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		slog.Info("request", "method", r.Method, "path", r.URL.Path)
		next.ServeHTTP(w, r)
	})
}
```

使用：

```go
handler := logging(mux)
http.ListenAndServe(":8080", handler)
```

## 请求超时

生产服务不要直接使用零配置 `http.Server`。

```go
server := &http.Server{
	Addr:              ":8080",
	Handler:           mux,
	ReadHeaderTimeout: 5 * time.Second,
	ReadTimeout:       10 * time.Second,
	WriteTimeout:      10 * time.Second,
	IdleTimeout:       60 * time.Second,
}

if err := server.ListenAndServe(); err != nil && err != http.ErrServerClosed {
	return err
}
```

## 优雅关闭

```go
ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
defer stop()

server := &http.Server{
	Addr:    ":8080",
	Handler: mux,
}

go func() {
	if err := server.ListenAndServe(); err != nil && err != http.ErrServerClosed {
		slog.Error("server failed", "err", err)
	}
}()

<-ctx.Done()

shutdownCtx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

if err := server.Shutdown(shutdownCtx); err != nil {
	return err
}
```

## Handler 测试

```go
func TestHealth(t *testing.T) {
	req := httptest.NewRequest(http.MethodGet, "/health", nil)
	rec := httptest.NewRecorder()

	handler := http.HandlerFunc(health)
	handler.ServeHTTP(rec, req)

	if rec.Code != http.StatusOK {
		t.Fatalf("status = %d", rec.Code)
	}
}
```

## 练习

1. 写一个 `/health` 接口，返回 `{"status":"ok"}`。
2. 写一个 `POST /echo` 接口，读取 JSON 后原样返回。
3. 写一个日志 middleware，记录 method 和 path。
4. 给 `/health` 写单元测试。
5. 把服务改成使用 `http.Server` 并设置超时。

## 本章验收

- [ ] 能实现 `/health`。
- [ ] 能实现 `POST /echo`。
- [ ] 能写统一 `writeJSON`。
- [ ] 能写日志 middleware。
- [ ] 能使用 `http.Server` 设置超时。
- [ ] 能写 handler 测试。
