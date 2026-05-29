# REST API 项目

这个项目实现一个待办事项 REST API。它会综合使用 HTTP、JSON、分层结构、错误处理、测试和数据库。

本文使用 Go 标准库 ServeMux 的方法路由和路径参数写法，要求 Go 1.22 或更新版本。

建议先读：

- [10-HTTP与Web服务](./10-HTTP与Web服务.md)
- [11-数据库编程](./11-数据库编程.md)
- [24-接口设计与依赖注入](./24-接口设计与依赖注入.md)
- [27-HTTP API设计与服务端工程](./27-HTTP%20API设计与服务端工程.md)
- [28-数据库设计与SQLite实践](./28-数据库设计与SQLite实践.md)

## 功能目标

接口：

```text
GET    /health
GET    /todos
POST   /todos
GET    /todos/{id}
PATCH  /todos/{id}
DELETE /todos/{id}
```

数据模型：

```json
{
  "id": 1,
  "title": "learn go",
  "done": false,
  "created_at": "2026-05-29T10:00:00Z"
}
```

## 学习目标

做完本项目，你应该掌握：

- 如何设计 REST API。
- 如何拆分 HTTP 层、业务层和存储层。
- 如何通过接口替换内存存储和数据库存储。
- 如何统一 JSON 响应和错误响应。
- 如何写 handler 测试。
- 如何配置 HTTP 服务超时和优雅关闭。

## 开发里程碑

| 里程碑 | 交付内容 | 验收方式 |
|---|---|---|
| M1：HTTP 骨架 | `/health`、`http.Server`、薄 `main` | `go run ./cmd/api`；`curl /health` |
| M2：内存 CRUD | `TodoStore` 接口、`MemoryStore`、全部 handler 使用内存存储 | curl 完成创建、查询、修改、删除 |
| M3：测试 | `/health`、`POST /todos`、未找到、非法 JSON 测试 | `go test ./...` 通过 |
| M4：SQLite 持久化 | `SQLiteStore`、启动建表、数据落盘 | 重启服务后数据仍存在 |
| M5：工程化 | 请求日志、recover、优雅关闭、配置化端口和数据库路径 | Ctrl+C 可优雅退出，日志可定位请求 |

## 项目结构

```text
todoapi/
  go.mod
  cmd/
    api/
      main.go
  internal/
    httpapi/
      server.go
      todo_handler.go
      response.go
    store/
      todo.go
      memory.go
```

先用内存存储完成 API，再替换成 SQLite。

## 初始化

```powershell
mkdir todoapi
cd todoapi
go mod init example.com/todoapi
mkdir cmd\api
mkdir internal\httpapi
mkdir internal\store
```

## API 设计细节

### 创建 todo

请求：

```http
POST /todos
Content-Type: application/json

{"title":"learn go"}
```

成功响应：

```json
{
  "id": 1,
  "title": "learn go",
  "done": false,
  "created_at": "2026-05-29T10:00:00Z"
}
```

错误：

- 空标题：`400 Bad Request`
- 非法 JSON：`400 Bad Request`

### 更新 todo

请求：

```http
PATCH /todos/1
Content-Type: application/json

{"done":true}
```

说明：

- `title` 和 `done` 都可选。
- 用指针字段区分“没传”和“传了零值”。

```go
type updateTodoRequest struct {
	Title *string `json:"title"`
	Done  *bool   `json:"done"`
}
```

### 错误响应

统一格式：

```json
{
  "error": "todo not found"
}
```

## 存储接口

`internal/store/todo.go`：

```go
package store

import (
	"context"
	"errors"
	"time"
)

var ErrNotFound = errors.New("not found")

type Todo struct {
	ID        int64     `json:"id"`
	Title     string    `json:"title"`
	Done      bool      `json:"done"`
	CreatedAt time.Time `json:"created_at"`
}

type CreateTodo struct {
	Title string
}

type UpdateTodo struct {
	Title *string
	Done  *bool
}

type TodoStore interface {
	List(ctx context.Context) ([]Todo, error)
	Get(ctx context.Context, id int64) (Todo, error)
	Create(ctx context.Context, input CreateTodo) (Todo, error)
	Update(ctx context.Context, id int64, input UpdateTodo) (Todo, error)
	Delete(ctx context.Context, id int64) error
}
```

## Handler 完整实现参考

`internal/httpapi/todo_handler.go` 可按这个方向补完整。

```go
package httpapi

import (
	"encoding/json"
	"errors"
	"net/http"
	"strconv"
	"strings"

	"example.com/todoapi/internal/store"
)

type createTodoRequest struct {
	Title string `json:"title"`
}

type updateTodoRequest struct {
	Title *string `json:"title"`
	Done  *bool   `json:"done"`
}

func (s *Server) listTodos(w http.ResponseWriter, r *http.Request) {
	todos, err := s.store.List(r.Context())
	if err != nil {
		writeError(w, http.StatusInternalServerError, "list todos failed")
		return
	}
	writeJSON(w, http.StatusOK, todos)
}

func (s *Server) createTodo(w http.ResponseWriter, r *http.Request) {
	var req createTodoRequest
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		writeError(w, http.StatusBadRequest, "invalid json")
		return
	}

	title := strings.TrimSpace(req.Title)
	if title == "" {
		writeError(w, http.StatusBadRequest, "title is required")
		return
	}

	todo, err := s.store.Create(r.Context(), store.CreateTodo{Title: title})
	if err != nil {
		writeError(w, http.StatusInternalServerError, "create todo failed")
		return
	}
	writeJSON(w, http.StatusCreated, todo)
}

func (s *Server) getTodo(w http.ResponseWriter, r *http.Request) {
	id, ok := parseTodoID(w, r)
	if !ok {
		return
	}

	todo, err := s.store.Get(r.Context(), id)
	if err != nil {
		s.handleStoreError(w, err)
		return
	}
	writeJSON(w, http.StatusOK, todo)
}

func (s *Server) updateTodo(w http.ResponseWriter, r *http.Request) {
	id, ok := parseTodoID(w, r)
	if !ok {
		return
	}

	var req updateTodoRequest
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		writeError(w, http.StatusBadRequest, "invalid json")
		return
	}

	if req.Title != nil {
		title := strings.TrimSpace(*req.Title)
		if title == "" {
			writeError(w, http.StatusBadRequest, "title is required")
			return
		}
		req.Title = &title
	}

	todo, err := s.store.Update(r.Context(), id, store.UpdateTodo{
		Title: req.Title,
		Done:  req.Done,
	})
	if err != nil {
		s.handleStoreError(w, err)
		return
	}
	writeJSON(w, http.StatusOK, todo)
}

func (s *Server) deleteTodo(w http.ResponseWriter, r *http.Request) {
	id, ok := parseTodoID(w, r)
	if !ok {
		return
	}

	if err := s.store.Delete(r.Context(), id); err != nil {
		s.handleStoreError(w, err)
		return
	}
	w.WriteHeader(http.StatusNoContent)
}

func parseTodoID(w http.ResponseWriter, r *http.Request) (int64, bool) {
	id, err := strconv.ParseInt(r.PathValue("id"), 10, 64)
	if err != nil || id <= 0 {
		writeError(w, http.StatusBadRequest, "invalid id")
		return 0, false
	}
	return id, true
}

func (s *Server) handleStoreError(w http.ResponseWriter, err error) {
	if errors.Is(err, store.ErrNotFound) {
		writeError(w, http.StatusNotFound, "todo not found")
		return
	}
	writeError(w, http.StatusInternalServerError, "internal server error")
}
```

## 内存存储

`internal/store/memory.go`：

```go
package store

import (
	"context"
	"sync"
	"time"
)

type MemoryStore struct {
	mu     sync.Mutex
	nextID int64
	todos  map[int64]Todo
}

func NewMemoryStore() *MemoryStore {
	return &MemoryStore{
		nextID: 1,
		todos:  make(map[int64]Todo),
	}
}

func (s *MemoryStore) List(ctx context.Context) ([]Todo, error) {
	s.mu.Lock()
	defer s.mu.Unlock()

	todos := make([]Todo, 0, len(s.todos))
	for _, todo := range s.todos {
		todos = append(todos, todo)
	}
	return todos, nil
}

func (s *MemoryStore) Get(ctx context.Context, id int64) (Todo, error) {
	s.mu.Lock()
	defer s.mu.Unlock()

	todo, ok := s.todos[id]
	if !ok {
		return Todo{}, ErrNotFound
	}
	return todo, nil
}

func (s *MemoryStore) Create(ctx context.Context, input CreateTodo) (Todo, error) {
	s.mu.Lock()
	defer s.mu.Unlock()

	todo := Todo{
		ID:        s.nextID,
		Title:     input.Title,
		Done:      false,
		CreatedAt: time.Now().UTC(),
	}
	s.todos[todo.ID] = todo
	s.nextID++

	return todo, nil
}

func (s *MemoryStore) Update(ctx context.Context, id int64, input UpdateTodo) (Todo, error) {
	s.mu.Lock()
	defer s.mu.Unlock()

	todo, ok := s.todos[id]
	if !ok {
		return Todo{}, ErrNotFound
	}

	if input.Title != nil {
		todo.Title = *input.Title
	}
	if input.Done != nil {
		todo.Done = *input.Done
	}

	s.todos[id] = todo
	return todo, nil
}

func (s *MemoryStore) Delete(ctx context.Context, id int64) error {
	s.mu.Lock()
	defer s.mu.Unlock()

	if _, ok := s.todos[id]; !ok {
		return ErrNotFound
	}
	delete(s.todos, id)
	return nil
}
```

## Handler 测试示例

```go
func TestCreateTodo(t *testing.T) {
	s := NewServer(store.NewMemoryStore())

	req := httptest.NewRequest(http.MethodPost, "/todos", strings.NewReader(`{"title":"learn go"}`))
	req.Header.Set("Content-Type", "application/json")
	rec := httptest.NewRecorder()

	s.ServeHTTP(rec, req)

	if rec.Code != http.StatusCreated {
		t.Fatalf("status = %d, want %d", rec.Code, http.StatusCreated)
	}

	var todo store.Todo
	if err := json.Unmarshal(rec.Body.Bytes(), &todo); err != nil {
		t.Fatal(err)
	}
	if todo.Title != "learn go" {
		t.Fatalf("title = %q", todo.Title)
	}
}
```

测试未找到：

```go
func TestGetTodoNotFound(t *testing.T) {
	s := NewServer(store.NewMemoryStore())

	req := httptest.NewRequest(http.MethodGet, "/todos/999", nil)
	rec := httptest.NewRecorder()

	s.ServeHTTP(rec, req)

	if rec.Code != http.StatusNotFound {
		t.Fatalf("status = %d, want %d", rec.Code, http.StatusNotFound)
	}
}
```

## 响应工具

`internal/httpapi/response.go`：

```go
package httpapi

import (
	"encoding/json"
	"net/http"
)

func writeJSON(w http.ResponseWriter, status int, v any) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(status)
	json.NewEncoder(w).Encode(v)
}

func writeError(w http.ResponseWriter, status int, message string) {
	writeJSON(w, status, map[string]string{"error": message})
}
```

## HTTP Server

`internal/httpapi/server.go`：

```go
package httpapi

import (
	"net/http"

	"example.com/todoapi/internal/store"
)

type Server struct {
	store store.TodoStore
	mux   *http.ServeMux
}

func NewServer(store store.TodoStore) *Server {
	s := &Server{
		store: store,
		mux:   http.NewServeMux(),
	}
	s.routes()
	return s
}

func (s *Server) routes() {
	s.mux.HandleFunc("GET /health", s.health)
	s.mux.HandleFunc("GET /todos", s.listTodos)
	s.mux.HandleFunc("POST /todos", s.createTodo)
	s.mux.HandleFunc("GET /todos/{id}", s.getTodo)
	s.mux.HandleFunc("PATCH /todos/{id}", s.updateTodo)
	s.mux.HandleFunc("DELETE /todos/{id}", s.deleteTodo)
}

func (s *Server) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	s.mux.ServeHTTP(w, r)
}

func (s *Server) health(w http.ResponseWriter, r *http.Request) {
	writeJSON(w, http.StatusOK, map[string]string{"status": "ok"})
}
```

## Todo Handler 思路

`internal/httpapi/todo_handler.go` 中实现：

```go
func (s *Server) listTodos(w http.ResponseWriter, r *http.Request) {
	todos, err := s.store.List(r.Context())
	if err != nil {
		writeError(w, http.StatusInternalServerError, "list todos failed")
		return
	}
	writeJSON(w, http.StatusOK, todos)
}
```

解析 id：

```go
func parseID(r *http.Request) (int64, error) {
	return strconv.ParseInt(r.PathValue("id"), 10, 64)
}
```

创建请求：

```go
type createTodoRequest struct {
	Title string `json:"title"`
}
```

验证：

```go
if strings.TrimSpace(req.Title) == "" {
	writeError(w, http.StatusBadRequest, "title is required")
	return
}
```

错误映射：

```go
if errors.Is(err, store.ErrNotFound) {
	writeError(w, http.StatusNotFound, "todo not found")
	return
}
```

## main 入口

`cmd/api/main.go`：

```go
package main

import (
	"log/slog"
	"net/http"
	"os"
	"time"

	"example.com/todoapi/internal/httpapi"
	"example.com/todoapi/internal/store"
)

func main() {
	if err := run(); err != nil {
		slog.Error("server failed", "err", err)
		os.Exit(1)
	}
}

func run() error {
	store := store.NewMemoryStore()
	handler := httpapi.NewServer(store)

	server := &http.Server{
		Addr:              ":8080",
		Handler:           handler,
		ReadHeaderTimeout: 5 * time.Second,
		ReadTimeout:       10 * time.Second,
		WriteTimeout:      10 * time.Second,
		IdleTimeout:       60 * time.Second,
	}

	slog.Info("server started", "addr", server.Addr)
return server.ListenAndServe()
}
```

## 加入优雅关闭

把 `run` 改成接收 context，或在内部创建 signal context：

```go
func run() error {
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()

	store := store.NewMemoryStore()
	handler := httpapi.NewServer(store)

	server := &http.Server{
		Addr:              ":8080",
		Handler:           handler,
		ReadHeaderTimeout: 5 * time.Second,
		ReadTimeout:       10 * time.Second,
		WriteTimeout:      10 * time.Second,
		IdleTimeout:       60 * time.Second,
	}

	go func() {
		slog.Info("server started", "addr", server.Addr)
		if err := server.ListenAndServe(); err != nil && err != http.ErrServerClosed {
			slog.Error("server failed", "err", err)
		}
	}()

	<-ctx.Done()

	shutdownCtx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	return server.Shutdown(shutdownCtx)
}
```

## curl 测试

```powershell
curl http://localhost:8080/health
curl http://localhost:8080/todos
curl -X POST http://localhost:8080/todos -H "Content-Type: application/json" -d "{\"title\":\"learn go\"}"
curl http://localhost:8080/todos/1
curl -X PATCH http://localhost:8080/todos/1 -H "Content-Type: application/json" -d "{\"done\":true}"
curl -X DELETE http://localhost:8080/todos/1
```

完整验收顺序：

```powershell
go run ./cmd/api
```

另开终端：

```powershell
curl http://localhost:8080/health
curl -X POST http://localhost:8080/todos -H "Content-Type: application/json" -d "{\"title\":\"learn go\"}"
curl http://localhost:8080/todos
curl http://localhost:8080/todos/1
curl -X PATCH http://localhost:8080/todos/1 -H "Content-Type: application/json" -d "{\"done\":true}"
curl -X DELETE http://localhost:8080/todos/1
curl http://localhost:8080/todos/1
```

最后一个请求应返回 404。

## 后续升级

- 把 `MemoryStore` 替换成 SQLite store。
- 给 handler 写 `httptest` 单元测试。
- 添加请求日志 middleware。
- 添加优雅关闭。
- 添加配置文件或环境变量。
- 添加 Dockerfile。

## 练习

1. 补全 `todo_handler.go` 的所有 handler。
2. 给 `GET /health` 和 `POST /todos` 写测试。
3. 实现 SQLite 版本的 `TodoStore`。
4. 加入优雅关闭。

## 复盘问题

- handler 中有没有混入过多业务逻辑？
- 错误响应是否统一？
- 请求体是否做了校验？
- store 接口是否足够小？
- SQLite store 能否在不改 handler 的情况下替换 MemoryStore？
- 服务是否设置了超时和优雅关闭？
