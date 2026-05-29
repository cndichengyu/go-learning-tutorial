# 文件 IO 与 JSON

文件和 JSON 是项目中最常见的输入输出形式。Go 标准库已经覆盖大部分日常需求。

## 本章目标

学完本章后，你应该能：

- 读取和写入整个文件。
- 使用 `os.Open` 和 `defer Close` 管理文件资源。
- 使用 `bufio.Scanner` 按行读取。
- 使用 `filepath.Join` 处理跨平台路径。
- 使用 `encoding/json` 编码和解码结构体。
- 读取 JSON 配置文件。

延伸阅读：[23-标准库专题速查](./23-标准库专题速查.md)

## 读取整个文件

```go
data, err := os.ReadFile("config.json")
if err != nil {
	return err
}
fmt.Println(string(data))
```

写入整个文件：

```go
err := os.WriteFile("out.txt", []byte("hello"), 0644)
if err != nil {
	return err
}
```

## 打开文件

```go
f, err := os.Open("data.txt")
if err != nil {
	return err
}
defer f.Close()
```

逐行读取：

```go
scanner := bufio.NewScanner(f)
for scanner.Scan() {
	line := scanner.Text()
	fmt.Println(line)
}
if err := scanner.Err(); err != nil {
	return err
}
```

## 创建目录

```go
err := os.MkdirAll("data/output", 0755)
if err != nil {
	return err
}
```

路径拼接：

```go
path := filepath.Join("data", "output", "result.txt")
```

不要手写 `/` 或 `\`，跨平台时容易出错。

## JSON 编码

结构体：

```go
type User struct {
	ID    int    `json:"id"`
	Name  string `json:"name"`
	Email string `json:"email,omitempty"`
}
```

编码：

```go
u := User{ID: 1, Name: "Alice"}

data, err := json.Marshal(u)
if err != nil {
	return err
}
fmt.Println(string(data))
```

格式化输出：

```go
data, err := json.MarshalIndent(u, "", "  ")
```

## JSON 解码

```go
var u User
if err := json.Unmarshal(data, &u); err != nil {
	return err
}
```

从 reader 解码：

```go
dec := json.NewDecoder(r)
if err := dec.Decode(&u); err != nil {
	return err
}
```

写入 writer：

```go
enc := json.NewEncoder(w)
if err := enc.Encode(u); err != nil {
	return err
}
```

HTTP API 中更常用 `Decoder` 和 `Encoder`，因为请求体和响应体本来就是流。

## JSON tag

```go
type Product struct {
	ID        int     `json:"id"`
	Name      string  `json:"name"`
	Price     float64 `json:"price"`
	Internal  string  `json:"-"`
	CreatedAt string  `json:"created_at,omitempty"`
}
```

- `json:"id"`：指定字段名。
- `omitempty`：零值时省略。
- `json:"-"`：不参与 JSON 编码和解码。

## 配置文件示例

`config.json`：

```json
{
  "addr": ":8080",
  "database_url": "app.db"
}
```

读取：

```go
type Config struct {
	Addr        string `json:"addr"`
	DatabaseURL string `json:"database_url"`
}

func LoadConfig(path string) (Config, error) {
	data, err := os.ReadFile(path)
	if err != nil {
		return Config{}, fmt.Errorf("read config: %w", err)
	}

	var cfg Config
	if err := json.Unmarshal(data, &cfg); err != nil {
		return Config{}, fmt.Errorf("parse config: %w", err)
	}

	return cfg, nil
}
```

## CSV 简介

```go
f, err := os.Open("data.csv")
if err != nil {
	return err
}
defer f.Close()

r := csv.NewReader(f)
records, err := r.ReadAll()
if err != nil {
	return err
}
fmt.Println(records)
```

## 学习重点

- 简单小文件可以用 `os.ReadFile`。
- 流式读取用 `os.Open`、`bufio`、`io`。
- 文件打开成功后尽快 `defer f.Close()`。
- 路径拼接用 `filepath.Join`。
- JSON 字段必须导出才能被编码。
- API 或配置中常用 struct tag 控制字段名。

## 本章验收

- [ ] 能读取文本文件并统计行数。
- [ ] 能把结构体保存为 JSON。
- [ ] 能从 JSON 文件加载配置。
- [ ] 能解释 `omitempty` 和 `json:"-"`。
- [ ] 能用 `t.TempDir()` 测试文件逻辑。

## 练习

1. 读取一个文本文件，统计行数。
2. 写一个程序，把 `User` 列表保存为 JSON 文件。
3. 写一个程序，从 JSON 文件读取配置。
4. 写一个程序，读取 CSV 并输出每行第一列。
