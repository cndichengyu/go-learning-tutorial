# HTTP API 设计与服务端工程

本章从工程角度讲 Go HTTP 服务。重点不是“能返回 hello”，而是如何设计清晰、可测试、可维护的 API。

## HTTP 服务基本分层

推荐结构：

```text
cmd/api/main.go
internal/config
internal/httpapi
internal/service
internal/store
```

职责：

- `cmd/api`：启动程序，加载配置，组装依赖。
- `config`：读取和校验配置。
- `httpapi`：路由、handler、middleware、请求响应。
- `service`：业务规则。
- `store`：数据库访问。

依赖方向：

```text
httpapi -> service -> store
```

不要让 store 依赖 httpapi。

## Handler 的职责

handler 只做 HTTP 相关工作：

- 解析路径参数。
- 解析 query。
- 解析 JSON body。
- 调用 service。
- 把错误映射为 HTTP 状态码。
- 写 JSON 响应。

handler 不应该堆复杂业务逻辑。

## 请求和响应结构体

不要直接复用数据库模型作为请求体。

请求：

```go
type createTodoRequest struct {
	Title string `json:"title"`
}
```

响应：

```go
type todoResponse struct {
	ID        int64  `json:"id"`
	Title     string `json:"title"`
	Done      bool   `json:"done"`
	CreatedAt string `json:"created_at"`
}
```

好处：

- API 字段和内部模型解耦。
- 可以隐藏内部字段。
- 可以控制时间格式。
- 后续数据库结构变化不影响 API。

## JSON 响应工具

```go
func writeJSON(w http.ResponseWriter, status int, v any) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(status)
	if err := json.NewEncoder(w).Encode(v); err != nil {
		slog.Error("write json response", "err", err)
	}
}
```

错误响应：

```go
type errorResponse struct {
	Error string `json:"error"`
}

func writeError(w http.ResponseWriter, status int, message string) {
	writeJSON(w, status, errorResponse{Error: message})
}
```

## 请求体大小限制

避免客户端发送超大 body：

```go
r.Body = http.MaxBytesReader(w, r.Body, 1<<20) // 1MB
```

放在读取 JSON 之前。

## JSON 解码细节

基础：

```go
var req createTodoRequest
if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
	writeError(w, http.StatusBadRequest, "invalid json")
	return
}
```

严格一点：

```go
dec := json.NewDecoder(r.Body)
dec.DisallowUnknownFields()

if err := dec.Decode(&req); err != nil {
	writeError(w, http.StatusBadRequest, "invalid json")
	return
}
```

`DisallowUnknownFields` 可以拒绝未知字段，适合对 API 输入更严格的服务。

## 路径参数

Go 1.22+：

```go
mux.HandleFunc("GET /todos/{id}", s.getTodo)
```

读取：

```go
id, err := strconv.ParseInt(r.PathValue("id"), 10, 64)
if err != nil {
	writeError(w, http.StatusBadRequest, "invalid id")
	return
}
```

## Query 参数

```go
q := r.URL.Query()
limitText := q.Get("limit")
```

解析：

```go
limit := 20
if limitText != "" {
	n, err := strconv.Atoi(limitText)
	if err != nil || n <= 0 {
		writeError(w, http.StatusBadRequest, "invalid limit")
		return
	}
	limit = n
}
```

## 错误映射

service 或 store 返回业务错误：

```go
var ErrNotFound = errors.New("not found")
var ErrValidation = errors.New("validation failed")
```

handler 映射：

```go
switch {
case errors.Is(err, store.ErrNotFound):
	writeError(w, http.StatusNotFound, "todo not found")
case errors.Is(err, service.ErrValidation):
	writeError(w, http.StatusBadRequest, "invalid request")
default:
	slog.Error("request failed", "err", err)
	writeError(w, http.StatusInternalServerError, "internal server error")
}
```

不要把内部错误原样返回给客户端，避免泄露实现细节。

## Middleware 设计

middleware 类型：

```go
func logging(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		start := time.Now()
		next.ServeHTTP(w, r)
		slog.Info("request completed",
			"method", r.Method,
			"path", r.URL.Path,
			"duration", time.Since(start),
		)
	})
}
```

要记录状态码，需要包装 ResponseWriter：

```go
type statusRecorder struct {
	http.ResponseWriter
	status int
}

func (r *statusRecorder) WriteHeader(status int) {
	r.status = status
	r.ResponseWriter.WriteHeader(status)
}
```

使用：

```go
func logging(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		rec := &statusRecorder{ResponseWriter: w, status: http.StatusOK}
		start := time.Now()

		next.ServeHTTP(rec, r)

		slog.Info("request completed",
			"method", r.Method,
			"path", r.URL.Path,
			"status", rec.status,
			"duration", time.Since(start),
		)
	})
}
```

## recover middleware

```go
func recoverPanic(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		defer func() {
			if recovered := recover(); recovered != nil {
				slog.Error("panic recovered", "panic", recovered)
				writeError(w, http.StatusInternalServerError, "internal server error")
			}
		}()

		next.ServeHTTP(w, r)
	})
}
```

panic 不是业务错误处理方式。recover middleware 只是最后防线。

## 超时设置

服务端：

```go
server := &http.Server{
	Addr:              cfg.Addr,
	Handler:           handler,
	ReadHeaderTimeout: 5 * time.Second,
	ReadTimeout:       10 * time.Second,
	WriteTimeout:      10 * time.Second,
	IdleTimeout:       60 * time.Second,
}
```

含义：

- `ReadHeaderTimeout`：读取请求头最大时间。
- `ReadTimeout`：读取整个请求最大时间。
- `WriteTimeout`：写响应最大时间。
- `IdleTimeout`：keep-alive 空闲连接最大时间。

## 优雅关闭

```go
ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
defer stop()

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

优雅关闭会：

- 停止接收新连接。
- 等待正在处理的请求完成。
- 超时后强制结束。

## CORS 简介

如果前端页面和 API 不同源，浏览器可能触发 CORS。

简单开发版 middleware：

```go
func cors(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Access-Control-Allow-Origin", "*")
		w.Header().Set("Access-Control-Allow-Methods", "GET, POST, PATCH, DELETE, OPTIONS")
		w.Header().Set("Access-Control-Allow-Headers", "Content-Type, Authorization")

		if r.Method == http.MethodOptions {
			w.WriteHeader(http.StatusNoContent)
			return
		}

		next.ServeHTTP(w, r)
	})
}
```

生产环境不要随便 `*`，应限制具体域名。

## API 版本

简单方式：

```text
/api/v1/todos
```

版本化适合公开 API。个人学习项目可以先不做，但要知道真实项目中 API 兼容性很重要。

## 健康检查

基础：

```text
GET /health
```

返回：

```json
{"status":"ok"}
```

更细：

- `/live`：进程是否活着。
- `/ready`：是否准备好接收流量，例如数据库是否可用。

## 本章练习

1. 给 todoapi 添加统一错误响应结构。
2. 给 todoapi 添加请求日志 middleware，记录状态码和耗时。
3. 给 todoapi 添加 recover middleware。
4. 给 `POST /todos` 添加 body 大小限制。
5. 给 `GET /todos` 添加 `limit` 和 `offset` query 参数。

