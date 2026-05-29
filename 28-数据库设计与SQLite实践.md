# 数据库设计与 SQLite 实践

本章把 `database/sql` 和 SQLite 项目实践讲细一点。学习阶段用 SQLite 很合适，因为它不需要单独部署数据库服务。

## 为什么先学 database/sql

Go 的 `database/sql` 是标准抽象层，理解它能帮助你以后切换数据库或使用更高级库。

核心对象：

- `*sql.DB`：数据库连接池，不是单个连接。
- `*sql.Row`：单行查询结果。
- `*sql.Rows`：多行查询结果。
- `*sql.Tx`：事务。
- `*sql.Stmt`：预编译语句。

## SQLite driver 选择

常见选择：

- `modernc.org/sqlite`：纯 Go，安装简单。
- `github.com/mattn/go-sqlite3`：成熟，但依赖 CGO。

学习阶段推荐纯 Go driver，减少环境问题。

安装：

```powershell
go get modernc.org/sqlite
```

导入：

```go
import _ "modernc.org/sqlite"
```

前面的 `_` 表示只执行包初始化，注册 driver，不直接使用包名。

## 打开数据库

```go
db, err := sql.Open("sqlite", "app.db")
if err != nil {
	return err
}

if err := db.Ping(); err != nil {
	db.Close()
	return err
}
```

注意：

- `sql.Open` 主要是创建 DB 对象，不保证立刻连通。
- 用 `Ping` 验证连接可用。
- 程序退出时 `db.Close()`。

## SQLite 连接池建议

SQLite 是文件数据库，多写并发容易锁。

学习项目可设置：

```go
db.SetMaxOpenConns(1)
```

这样牺牲部分并发写入能力，但减少 `database is locked`。

## 表结构设计

Todo 表：

```sql
CREATE TABLE IF NOT EXISTS todos (
	id INTEGER PRIMARY KEY AUTOINCREMENT,
	title TEXT NOT NULL,
	done INTEGER NOT NULL DEFAULT 0,
	created_at TEXT NOT NULL,
	updated_at TEXT NOT NULL
);
```

说明：

- SQLite 没有严格布尔类型，常用 `0/1`。
- 时间可以存 RFC3339 字符串。
- `created_at` 和 `updated_at` 方便排序和审计。

## 初始化 schema

```go
func migrate(db *sql.DB) error {
	const schema = `
CREATE TABLE IF NOT EXISTS todos (
	id INTEGER PRIMARY KEY AUTOINCREMENT,
	title TEXT NOT NULL,
	done INTEGER NOT NULL DEFAULT 0,
	created_at TEXT NOT NULL,
	updated_at TEXT NOT NULL
);`

	if _, err := db.Exec(schema); err != nil {
		return fmt.Errorf("migrate database: %w", err)
	}
	return nil
}
```

小项目可以启动时执行 `CREATE TABLE IF NOT EXISTS`。生产项目通常使用专门迁移工具。

## SQLiteStore 结构

```go
type SQLiteStore struct {
	db *sql.DB
}

func NewSQLiteStore(path string) (*SQLiteStore, error) {
	db, err := sql.Open("sqlite", path)
	if err != nil {
		return nil, fmt.Errorf("open database: %w", err)
	}
	db.SetMaxOpenConns(1)

	if err := db.Ping(); err != nil {
		db.Close()
		return nil, fmt.Errorf("ping database: %w", err)
	}

	if err := migrate(db); err != nil {
		db.Close()
		return nil, err
	}

	return &SQLiteStore{db: db}, nil
}

func (s *SQLiteStore) Close() error {
	return s.db.Close()
}
```

## Create

```go
func (s *SQLiteStore) Create(ctx context.Context, input CreateTodo) (Todo, error) {
	now := time.Now().UTC()
	result, err := s.db.ExecContext(ctx, `
INSERT INTO todos (title, done, created_at, updated_at)
VALUES (?, ?, ?, ?)`,
		input.Title,
		false,
		now.Format(time.RFC3339Nano),
		now.Format(time.RFC3339Nano),
	)
	if err != nil {
		return Todo{}, fmt.Errorf("insert todo: %w", err)
	}

	id, err := result.LastInsertId()
	if err != nil {
		return Todo{}, fmt.Errorf("get inserted id: %w", err)
	}

	return s.Get(ctx, id)
}
```

## Get

```go
func (s *SQLiteStore) Get(ctx context.Context, id int64) (Todo, error) {
	var todo Todo
	var createdAt string
	var updatedAt string

	err := s.db.QueryRowContext(ctx, `
SELECT id, title, done, created_at, updated_at
FROM todos
WHERE id = ?`, id).Scan(
		&todo.ID,
		&todo.Title,
		&todo.Done,
		&createdAt,
		&updatedAt,
	)
	if err != nil {
		if errors.Is(err, sql.ErrNoRows) {
			return Todo{}, ErrNotFound
		}
		return Todo{}, fmt.Errorf("get todo %d: %w", id, err)
	}

	todo.CreatedAt, err = time.Parse(time.RFC3339Nano, createdAt)
	if err != nil {
		return Todo{}, fmt.Errorf("parse created_at: %w", err)
	}
	todo.UpdatedAt, err = time.Parse(time.RFC3339Nano, updatedAt)
	if err != nil {
		return Todo{}, fmt.Errorf("parse updated_at: %w", err)
	}

	return todo, nil
}
```

## List

```go
func (s *SQLiteStore) List(ctx context.Context) ([]Todo, error) {
	rows, err := s.db.QueryContext(ctx, `
SELECT id, title, done, created_at, updated_at
FROM todos
ORDER BY id DESC`)
	if err != nil {
		return nil, fmt.Errorf("list todos: %w", err)
	}
	defer rows.Close()

	var todos []Todo
	for rows.Next() {
		var todo Todo
		var createdAt string
		var updatedAt string
		if err := rows.Scan(&todo.ID, &todo.Title, &todo.Done, &createdAt, &updatedAt); err != nil {
			return nil, fmt.Errorf("scan todo: %w", err)
		}

		todo.CreatedAt, err = time.Parse(time.RFC3339Nano, createdAt)
		if err != nil {
			return nil, fmt.Errorf("parse created_at: %w", err)
		}
		todo.UpdatedAt, err = time.Parse(time.RFC3339Nano, updatedAt)
		if err != nil {
			return nil, fmt.Errorf("parse updated_at: %w", err)
		}

		todos = append(todos, todo)
	}
	if err := rows.Err(); err != nil {
		return nil, fmt.Errorf("iterate todos: %w", err)
	}

	return todos, nil
}
```

## Update

简单做法：先 Get，再更新字段。

```go
func (s *SQLiteStore) Update(ctx context.Context, id int64, input UpdateTodo) (Todo, error) {
	todo, err := s.Get(ctx, id)
	if err != nil {
		return Todo{}, err
	}

	if input.Title != nil {
		todo.Title = *input.Title
	}
	if input.Done != nil {
		todo.Done = *input.Done
	}
	todo.UpdatedAt = time.Now().UTC()

	result, err := s.db.ExecContext(ctx, `
UPDATE todos
SET title = ?, done = ?, updated_at = ?
WHERE id = ?`,
		todo.Title,
		todo.Done,
		todo.UpdatedAt.Format(time.RFC3339Nano),
		id,
	)
	if err != nil {
		return Todo{}, fmt.Errorf("update todo %d: %w", id, err)
	}

	affected, err := result.RowsAffected()
	if err != nil {
		return Todo{}, fmt.Errorf("get rows affected: %w", err)
	}
	if affected == 0 {
		return Todo{}, ErrNotFound
	}

	return s.Get(ctx, id)
}
```

## Delete

```go
func (s *SQLiteStore) Delete(ctx context.Context, id int64) error {
	result, err := s.db.ExecContext(ctx, `DELETE FROM todos WHERE id = ?`, id)
	if err != nil {
		return fmt.Errorf("delete todo %d: %w", id, err)
	}

	affected, err := result.RowsAffected()
	if err != nil {
		return fmt.Errorf("get rows affected: %w", err)
	}
	if affected == 0 {
		return ErrNotFound
	}
	return nil
}
```

## 事务示例

```go
func (s *SQLiteStore) MarkAllDone(ctx context.Context) error {
	tx, err := s.db.BeginTx(ctx, nil)
	if err != nil {
		return fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	now := time.Now().UTC().Format(time.RFC3339Nano)
	if _, err := tx.ExecContext(ctx, `UPDATE todos SET done = 1, updated_at = ?`, now); err != nil {
		return fmt.Errorf("mark all done: %w", err)
	}

	if err := tx.Commit(); err != nil {
		return fmt.Errorf("commit tx: %w", err)
	}
	return nil
}
```

## 测试 SQLiteStore

```go
func newTestStore(t *testing.T) *SQLiteStore {
	t.Helper()

	path := filepath.Join(t.TempDir(), "test.db")
	store, err := NewSQLiteStore(path)
	if err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() {
		store.Close()
	})
	return store
}
```

使用：

```go
func TestSQLiteStoreCreateGet(t *testing.T) {
	store := newTestStore(t)
	ctx := context.Background()

	created, err := store.Create(ctx, CreateTodo{Title: "learn go"})
	if err != nil {
		t.Fatal(err)
	}

	got, err := store.Get(ctx, created.ID)
	if err != nil {
		t.Fatal(err)
	}
	if got.Title != "learn go" {
		t.Fatalf("title = %q", got.Title)
	}
}
```

## SQL 安全

不要拼接用户输入：

```go
query := "SELECT * FROM todos WHERE title = '" + title + "'"
```

应使用参数化：

```go
row := db.QueryRowContext(ctx, `SELECT * FROM todos WHERE title = ?`, title)
```

## 迁移策略

学习项目：

- 启动时执行 `CREATE TABLE IF NOT EXISTS`。
- schema 变化时手动调整。

稍正式项目：

- 使用迁移文件。
- 每个版本一个 up/down SQL。
- 记录已执行版本。

示例：

```text
migrations/
  001_create_todos.sql
  002_add_due_date.sql
```

## 本章练习

1. 用 SQLite 实现 Todo CRUD。
2. 给 SQLiteStore 写 Create/Get/List/Update/Delete 测试。
3. 把 REST API 的 MemoryStore 替换成 SQLiteStore。
4. 添加 `updated_at` 字段。
5. 添加 `MarkAllDone`，使用事务更新全部记录。

