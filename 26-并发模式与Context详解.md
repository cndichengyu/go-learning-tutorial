# 并发模式与 Context 详解

Go 并发不是“多开 goroutine 就行”。真正重要的是生命周期、取消、错误传播、并发上限和资源释放。

## 并发和并行

并发关注结构：同时处理多个任务。

并行关注执行：多个任务在多个 CPU 核上真正同时运行。

Go 的 goroutine 让并发写法很轻量，但并发程序依然需要清晰的退出机制。

## goroutine 生命周期

启动：

```go
go func() {
	doWork()
}()
```

风险：

- 主函数提前退出。
- goroutine 阻塞在 channel。
- goroutine 等待永远不会发生的事件。
- goroutine 内部错误没人接收。

原则：

- 谁启动 goroutine，谁负责知道它什么时候结束。
- 长时间 goroutine 应支持 context 取消。
- 不要无上限启动 goroutine。

## WaitGroup 正确用法

```go
var wg sync.WaitGroup

for _, job := range jobs {
	job := job
	wg.Add(1)
	go func() {
		defer wg.Done()
		process(job)
	}()
}

wg.Wait()
```

注意：

- `wg.Add(1)` 应在启动 goroutine 前调用。
- goroutine 内第一时间 `defer wg.Done()`。
- 不要复制 WaitGroup。

## channel 方向

函数参数可以限制 channel 方向：

```go
func producer(out chan<- int) {
	defer close(out)
	for i := 0; i < 10; i++ {
		out <- i
	}
}

func consumer(in <-chan int) {
	for v := range in {
		fmt.Println(v)
	}
}
```

好处：

- 编译器防止误用。
- 读代码更清楚。

## channel 关闭规则

规则：

- 发送方关闭 channel。
- 接收方通过第二个返回值判断是否关闭。
- 多发送方时，不要让任意发送方直接 close，需要协调。

接收：

```go
v, ok := <-ch
if !ok {
	// channel closed
}
```

range：

```go
for v := range ch {
	fmt.Println(v)
}
```

range 会在 channel 关闭且数据读完后退出。

## select 模式

### 超时

```go
select {
case result := <-resultCh:
	return result, nil
case <-time.After(3 * time.Second):
	return Result{}, fmt.Errorf("timeout")
}
```

### 取消

```go
select {
case jobs <- job:
case <-ctx.Done():
	return ctx.Err()
}
```

### 非阻塞

```go
select {
case ch <- value:
default:
	// channel not ready
}
```

非阻塞 default 不要滥用，容易写出忙等循环。

## context 的职责

context 用于：

- 取消。
- 超时。
- 截止时间。
- 请求范围值。

不用于：

- 可选参数。
- 全局配置。
- 长期保存到结构体。

常见函数签名：

```go
func (s *Service) Do(ctx context.Context, input Input) (Output, error)
```

`ctx` 通常是第一个参数。

## context.WithCancel

```go
ctx, cancel := context.WithCancel(context.Background())
defer cancel()

go func() {
	time.Sleep(time.Second)
	cancel()
}()

<-ctx.Done()
fmt.Println(ctx.Err())
```

## context.WithTimeout

```go
ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
defer cancel()

if err := callExternal(ctx); err != nil {
	return err
}
```

一定调用 `cancel()`，释放定时器资源。

## context 在 HTTP 中的使用

服务端 handler 中：

```go
func (s *Server) getTodo(w http.ResponseWriter, r *http.Request) {
	todo, err := s.store.Get(r.Context(), id)
}
```

客户端断开连接或请求超时后，`r.Context()` 会取消。

HTTP client 中：

```go
req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
resp, err := client.Do(req)
```

## worker pool 标准结构

```go
func Run(ctx context.Context, inputs []Input, workers int) ([]Result, error) {
	jobs := make(chan Input)
	results := make(chan Result)

	var wg sync.WaitGroup
	for i := 0; i < workers; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for job := range jobs {
				result := process(ctx, job)
				select {
				case results <- result:
				case <-ctx.Done():
					return
				}
			}
		}()
	}

	go func() {
		defer close(jobs)
		for _, input := range inputs {
			select {
			case jobs <- input:
			case <-ctx.Done():
				return
			}
		}
	}()

	go func() {
		wg.Wait()
		close(results)
	}()

	var out []Result
	for result := range results {
		out = append(out, result)
	}
	return out, ctx.Err()
}
```

关键点：

- jobs 由发送方关闭。
- results 在所有 worker 完成后关闭。
- 发送 jobs 和 results 都监听 ctx。
- worker 数量限制并发。

## 错误传播

简单方式：结果里带 error。

```go
type Result struct {
	Value int
	Err   error
}
```

如果任意错误都要取消全部任务，可以用 context cancel：

```go
ctx, cancel := context.WithCancel(ctx)
defer cancel()

// 某个 worker 遇到错误时：
cancel()
```

标准库没有内置 errgroup，但实际项目常用 `golang.org/x/sync/errgroup`。学习阶段先理解 WaitGroup 和 context，再使用 errgroup。

## 限制并发的信号量写法

```go
sem := make(chan struct{}, 5)

for _, job := range jobs {
	job := job
	sem <- struct{}{}
	go func() {
		defer func() { <-sem }()
		process(job)
	}()
}
```

更完整时仍然需要 WaitGroup 等待所有 goroutine 完成。

## Mutex 和 channel 怎么选

使用 Mutex：

- 保护共享内存。
- 读写一个 map、计数器、缓存。
- 逻辑是“访问同一份状态”。

使用 channel：

- 任务分发。
- 结果收集。
- 事件通知。
- goroutine 之间传递所有权。

不要为了“Go 风格”强行用 channel。Mutex 在 Go 中非常常见。

## 常见并发 bug

### 忘记 Done

```go
wg.Add(1)
go func() {
	doWork()
	// 忘记 wg.Done()
}()
wg.Wait()
```

修复：

```go
defer wg.Done()
```

### channel 没关闭

```go
for v := range ch {
	fmt.Println(v)
}
```

如果发送方不 close，range 永远不退出。

### 无缓冲 channel 双方互等

```go
ch := make(chan int)
ch <- 1
fmt.Println(<-ch)
```

同一个 goroutine 中先发送会阻塞，因为没有接收者。

### 数据竞争

```go
count := 0
for i := 0; i < 100; i++ {
	go func() {
		count++
	}()
}
```

修复：

- Mutex。
- atomic。
- channel 汇总。

## 本章练习

1. 写生产者消费者，生产 1 到 100，消费者计算平方。
2. 写 worker pool，支持 context 取消。
3. 写一个程序故意制造死锁，然后修复。
4. 写一个程序故意制造数据竞争，用 `go test -race` 检测。
5. 给 URL 检查器添加 Ctrl+C 取消。

