---
title: 'Golang channel：hchan、环形缓冲与简易实现'
pubDatetime: 2026-12-07
description: '从 hchan 与环形缓冲区到收发阻塞队列，以及一份简易的 channel 实现。'
author: 'zzh0u'
tags: ['技术', 'Golang']
---

`channel` 日常用起来是管道，变量本身是一个指向 `hchan` 的指针，赋值和传参拷的是这份指针。有缓冲时靠一块环形缓冲区排队；缓冲满或空时，发送方、接收方挂进等待队列，由对端唤醒。`goroutine` 之间用它交接数据，送出或取到的同时完成同步。

## hchan 结构体

运行时里，channel 的头是 `hchan`。变量里只留一个指向它的指针，头和缓冲都在堆上：

```
   chan 变量
       |
       v
+--------------------------------------------------+
| hchan                                            |
| qcount    dataqsiz    elemsize    closed         |
| sendx     recvx                                  |
|                                                  |
| buf ──► [ slot0 | slot1 | ... | slotN-1 ]        |  ← 环形缓冲，长度 = dataqsiz
|                                                  |
| recvq ──► sudog ↔ sudog ↔ …                      |  ← 等待接收的 G
| sendq ──► sudog ↔ sudog ↔ …                      |  ← 等待发送的 G
| lock                                             |
+--------------------------------------------------+
```

```go
// Go 1.25 src/runtime/chan.go:34-60
type hchan struct {
	qcount   uint            // 缓冲里当前元素个数
	dataqsiz uint            // 环形缓冲容量；make(chan T, n) 的 n；无缓冲为 0
	buf      unsafe.Pointer  // 指向 dataqsiz 个元素的数组
	elemsize uint16          // 单个元素大小
	closed   uint32          // 非 0 表示已关闭
	timer    *timer          // 定时器相关，本文不展开
	elemtype *_type          // 元素类型
	sendx    uint            // 下次写入的下标
	recvx    uint            // 下次读出的下标
	recvq    waitq           // 阻塞在接收上的 sudog 链表
	sendq    waitq           // 阻塞在发送上的 sudog 链表
	bubble   *synctestBubble // 测试隔离域，本文不展开

	// lock 保护 hchan 全部字段，以及阻塞在这条 channel 上的 sudog 若干字段。
	lock mutex
}

type waitq struct {
	first *sudog
	last  *sudog
}
```

`make(chan T, n)` 分配这份 `hchan`；`n > 0` 时再带上长度为 `n` 的 `buf`。`dataqsiz` 创建后不再改：无缓冲是 0，有缓冲是 `n`。

挂起的 goroutine 不直接进 `waitq`，中间包一层 `sudog`[^sudog]。和 channel 收发相关的字段如下（其余字段给信号量等用，这里略去）：

```go
// Go 1.25 src/runtime/runtime2.go:328-369 节选
type sudog struct {
	g *g // 被挂起的 goroutine

	next *sudog 		// waitq 双向链表后继
	prev *sudog 		// waitq 双向链表前驱
	elem unsafe.Pointer // 待发送或待接收的数据（可能指向栈）

	......

	success bool   // true：对端交付了值；false：因 close 被唤醒
	c       *hchan // 阻塞在哪条 channel 上
}
```

`elem` 记的是调用方栈上或堆上的地址。无缓冲时，发送可以直接 `memmove`[^memmove] 到对方栈上的接收槽，不必经过 `buf`。

## 环形缓冲区

有缓冲 channel 的 `buf` 是一块定长数组。`sendx` 指向下次写入的槽，`recvx` 指向下次读出的槽，写满绕回 0。`qcount` 记当前有多少个元素。这就是环形缓冲[^ring]：

```
dataqsiz = 4，已写入 3 个元素（A B C），下次写 D、下次读 A

下标:     0     1     2     3
        +-----+-----+-----+-----+
buf:    |  A  |  B  |  C  |     |
        +-----+-----+-----+-----+
           ^                 ^
         recvx             sendx

qcount = 3
再发送一次：写入下标 3，sendx 回到 0，qcount = 4（满）
再接收一次：读出下标 0，recvx 到 1，qcount = 3
```

本质就是定长队列：`qcount == dataqsiz` 表示满，`qcount == 0` 表示空。无缓冲时 `dataqsiz == 0`，没有可用槽，收发只能由双方直接交接，或各自挂进等待队列。

## 发送

`c <- x` 编译成 `chansend`。第二个参数 `ep`（element pointer）指向待发送的值：

```go
// Go 1.25 src/runtime/chan.go:176
func chansend(c *hchan, ep unsafe.Pointer, block bool, callerpc uintptr) bool
```

`c == nil` 时阻塞发送会永久挂起。随后加上 `c.lock`，按固定顺序判定：

1. 已关闭 → 解锁并 panic（`send on closed channel`）
2. `recvq` 非空 → 与队头接收方直接交接
3. 缓冲未满（`qcount < dataqsiz`）→ 写入 `buf[sendx]`，推进下标与 `qcount`
4. 否则 → 用 `sudog` 包装当前 G，挂入 `sendq`，再 `gopark` 挂起

```
chansend
   │
   ├─ closed? ──────────────────────────► panic
   ├─ recvq 非空? ──► sendDirect ───────► goready(接收方)
   ├─ 缓冲未满? ───► 写入 buf[sendx] ───► 返回
   └─ 否则 ────────► 入 sendq + gopark ─► 等待唤醒
```

优先看 `recvq`，再看缓冲。已有接收方在等待时，值不必先入队再出队：`sendDirect` 把 `ep` 直接拷到接收方 `sudog.elem`，再 `goready` 对方。有缓冲时这条路径同样绕过 `buf`。

```go
// Go 1.25 src/runtime/chan.go:222-250 节选
lock(&c.lock)

if c.closed != 0 {
	unlock(&c.lock)
	panic(plainError("send on closed channel"))
}

if sg := c.recvq.dequeue(); sg != nil {
	// 已有接收方在等待：直接把值交给对方，绕过缓冲。
	send(c, sg, ep, func() { unlock(&c.lock) }, 3)
	return true
}

if c.qcount < c.dataqsiz {
	qp := chanbuf(c, c.sendx)
	typedmemmove(c.elemtype, qp, ep)
	c.sendx++
	if c.sendx == c.dataqsiz {
		c.sendx = 0
	}
	c.qcount++
	unlock(&c.lock)
	return true
}
```

缓冲满且无人接收时才阻塞：填好 `sudog`（`elem`、`g`、`c`），挂进 `sendq`，然后 `gopark`。被唤醒后查看 `success`：为 true，说明接收方已完成值的拷贝；为 false，说明由 `close` 唤醒，于是 panic。

## 接收

`<-c` 与 `v, ok := <-c` 都走 `chanrecv`。这里的 `ep` 同样是 element pointer，指向接收方用来接值的地址（只要同步、丢弃值时可以为 nil）：

```go
// Go 1.25 src/runtime/chan.go:524
func chanrecv(c *hchan, ep unsafe.Pointer, block bool) (selected, received bool)
```

`c == nil` 时阻塞接收同样永久挂起。

持锁后先看关闭态：

- 已关闭且 `qcount == 0`：写入零值，返回 `ok == false`
- 已关闭但缓冲里还有数据：继续从 `buf` 取，直到排空

未关闭时的判定顺序：

1. `sendq` 非空 → 与队头发送方配对，走 `recv`
2. `qcount > 0` → 从 `buf[recvx]` 取出，清槽，推进下标
3. 否则 → 挂进 `recvq` 并 `gopark`

```
chanrecv
   │
   ├─ closed 且缓冲空? ──► 零值, ok=false
   ├─ sendq 非空? ───────► recv ──────────────────► goready(发送方)
   ├─ 缓冲非空? ─────────► 读出 buf[recvx] ───────► 返回 ok=true
   └─ 否则 ──────────────► 入 recvq + gopark ─────► 等待唤醒
```

`sendq` 优先于从缓冲取数，保证 FIFO，也让因缓冲已满而阻塞的发送方尽快被唤醒。`recv` 分两种情况：

```
无缓冲：发送方栈 ──memmove──► 接收方栈

有缓冲且已满（buf 里是 A B，sendq 上有待发送 C 的 G）：

  接收前                    接收后
  recvx                      recvx/sendx
    v                          v
  [ A | B ]                  [ C | B ]
        ^
      sendx（已满）

  1. 把 A 拷贝给接收方
  2. 把 C 写入刚读空的那一格
  3. goready 发送方
```

```go
// Go 1.25 src/runtime/chan.go:702-745 节选
func recv(c *hchan, sg *sudog, ep unsafe.Pointer, unlockf func(), skip int) {
	if c.dataqsiz == 0 {
		if ep != nil {
			recvDirect(c.elemtype, sg, ep) // 无缓冲：栈到栈
		}
	} else {
		// 缓冲已满：取走队头，发送方的值写入同一槽。
		qp := chanbuf(c, c.recvx)
		if ep != nil {
			typedmemmove(c.elemtype, ep, qp)
		}
		typedmemmove(c.elemtype, qp, sg.elem)
		c.recvx++
		if c.recvx == c.dataqsiz {
			c.recvx = 0
		}
		c.sendx = c.recvx
	}
	sg.elem = nil
	gp := sg.g
	unlockf()
	sg.success = true
	goready(gp, skip+1)
}
```

从缓冲直接取时，读完会清槽，避免指针元素残留引用。阻塞接收被唤醒后同样查看 `success`：true 对应 `ok == true`；false 对应已关闭且无数据（`ok == false`）。

```go
// Go 1.25 src/runtime/chan.go:588-628 节选
if c.closed != 0 {
	if c.qcount == 0 {
		unlock(&c.lock)
		if ep != nil {
			typedmemclr(c.elemtype, ep)
		}
		return true, false
	}
	// 已关闭但缓冲仍有数据，继续往下取。
} else if sg := c.sendq.dequeue(); sg != nil {
	recv(c, sg, ep, func() { unlock(&c.lock) }, 3)
	return true, true
}

if c.qcount > 0 {
	qp := chanbuf(c, c.recvx)
	if ep != nil {
		typedmemmove(c.elemtype, ep, qp)
	}
	typedmemclr(c.elemtype, qp)
	c.recvx++
	if c.recvx == c.dataqsiz {
		c.recvx = 0
	}
	c.qcount--
	unlock(&c.lock)
	return true, true
}
```

无缓冲与有缓冲的差异如下：

| | 无缓冲 `make(chan T)` | 有缓冲 `make(chan T, n)` |
| --- | --- | --- |
| `dataqsiz` | 0 | n |
| 发送立刻成功的条件 | `recvq` 上已有接收方 | 缓冲未满，或已有接收方 |
| 接收立刻成功的条件 | `sendq` 上已有发送方 | 缓冲非空，或已有发送方 |
| 值拷贝路径 | 栈到栈（`sendDirect` / `recvDirect`） | 多数走 `buf`；配对时可直送 |

## close

`close(c)` 进入 `closechan`。`c == nil` 或已经关闭过，都会 panic。正常路径把 `closed` 置 1，清空两条等待队列，再唤醒其中的 G：

1. `recvq` 上的接收方：`success = false`，被唤醒后得到零值与 `ok == false`
2. `sendq` 上的发送方：`success = false`，被唤醒后 panic
3. 先解锁，再逐个 `goready`（持锁时不 ready 其他 G）

```go
// Go 1.25 src/runtime/chan.go:414-485 节选
func closechan(c *hchan) {
	if c == nil {
		panic(plainError("close of nil channel"))
	}
	lock(&c.lock)
	if c.closed != 0 {
		unlock(&c.lock)
		panic(plainError("close of closed channel"))
	}

	c.closed = 1

	var glist gList
	for {
		sg := c.recvq.dequeue()
		if sg == nil {
			break
		}
		if sg.elem != nil {
			typedmemclr(c.elemtype, sg.elem)
			sg.elem = nil
		}
		gp := sg.g
		sg.success = false
		glist.push(gp)
	}
	for {
		sg := c.sendq.dequeue()
		if sg == nil {
			break
		}
		sg.elem = nil
		gp := sg.g
		sg.success = false
		glist.push(gp)
	}
	unlock(&c.lock)

	for !glist.empty() {
		gp := glist.pop()
		goready(gp, 3)
	}
}
```

`close` 不动 `buf`。缓冲里还没读完的数据继续留着，之后的接收仍从环形缓冲取，直到 `qcount == 0`。因此「关闭」表示不会再有新的发送，已入队的值仍然有效。

关闭应由发送侧负责。多个 goroutine 同时 `close` 没有内置同步，第二次会 panic。

## nil channel 与赋值

```go
package main

import "fmt"

func main() {
	var c chan int
	fmt.Println(c == nil) // true
	// c <- 1   // 永久阻塞
	// <-c      // 永久阻塞
	// close(c) // panic: close of nil channel

	c = make(chan int, 1)
	c <- 1
	d := c
	fmt.Println(<-d) // 1，d 与 c 指向同一份 hchan
}
```

`var c chan int` 的变量里是 nil 指针，堆上还没有 `hchan`。`make` 分配的就是前文那个头（以及可选的 `buf`）。`d := c` 拷的是指针，两边操作同一条 channel。这和 map 一样：头在堆上，变量里只剩一个指针。

## 为什么这样设计

channel 把锁、队列和值传递收进一个类型。调用方写 `c <- x` / `<-c`，不必自己维护 `mutex` 加条件变量。环形缓冲固定容量，创建时一次分好，收发只推进两个下标，没有动态扩容。容量为 0 时退化为纯会合（rendezvous）[^rendezvous]：必须双方都到场才能完成一次传递，同步语义最强。

等待方用 `sudog` 挂起，对端到来或 `close` 时再 `goready`，避免线程空转。

## 简易实现

用「环形缓冲 + 两条件变量」对齐有缓冲 channel 的语义。锁用 `sync.Mutex`，阻塞用 `sync.Cond`。无缓冲直送、`select` 都略去；容量要求 `size > 0`：

```go
package main

import (
	"fmt"
	"sync"
)

type Chan[T any] struct {
	mu     sync.Mutex
	buf    []T
	sendx  int
	recvx  int
	count  int
	closed bool
	recvC  *sync.Cond // 缓冲空时接收方等待
	sendC  *sync.Cond // 缓冲满时发送方等待
}

func MakeChan[T any](size int) *Chan[T] {
	if size <= 0 {
		panic("size must be positive")
	}
	c := &Chan[T]{buf: make([]T, size)}
	c.recvC = sync.NewCond(&c.mu)
	c.sendC = sync.NewCond(&c.mu)
	return c
}

func (c *Chan[T]) Close() {
	c.mu.Lock()
	defer c.mu.Unlock()
	if c.closed {
		panic("close of closed channel")
	}
	c.closed = true
	c.recvC.Broadcast() // 唤醒所有接收方：可能拿到残留值或零值
	c.sendC.Broadcast() // 唤醒所有发送方：它们会 panic
}

func (c *Chan[T]) Send(v T) {
	c.mu.Lock()
	defer c.mu.Unlock()
	for c.count == len(c.buf) && !c.closed {
		// 缓冲已满：在 sendC 上等待，直到 Recv 取走元素或 Close。
		c.sendC.Wait()
	}
	if c.closed {
		panic("send on closed channel")
	}
	c.buf[c.sendx] = v
	c.sendx++
	if c.sendx == len(c.buf) {
		c.sendx = 0
	}
	c.count++
	c.recvC.Signal() // 若有接收方因缓冲为空而等待，唤醒其中一个
}

func (c *Chan[T]) Recv() (T, bool) {
	c.mu.Lock()
	defer c.mu.Unlock()
	for c.count == 0 && !c.closed {
		c.recvC.Wait()
	}
	var zero T
	if c.count == 0 { // 已关闭且缓冲空
		return zero, false
	}
	v := c.buf[c.recvx]
	c.buf[c.recvx] = zero // 清槽，避免残留引用阻碍 GC
	c.recvx++
	if c.recvx == len(c.buf) {
		c.recvx = 0
	}
	c.count--
	c.sendC.Signal() // 若有发送方因缓冲已满而等待，唤醒其中一个
	return v, true
}

func main() {
	c := MakeChan[int](2)
	c.Send(1)
	c.Send(2)

	v, ok := c.Recv()
	fmt.Println(v, ok) // 1 true

	go c.Send(3)
	fmt.Println(c.Recv()) // 2 true
	fmt.Println(c.Recv()) // 3 true

	c.Close()
	_, ok = c.Recv()
	fmt.Println(ok) // false
}
```

`Send` 在缓冲已满时于 `sendC` 上等待；未满则写入 `sendx`，并 `Signal` 接收方。`Recv` 在缓冲为空时于 `recvC` 上等待；非空则从 `recvx` 取出，并 `Signal` 发送方。`Close` 广播两侧：发送方被唤醒后若发现 `closed` 则 panic；接收方先取完残留元素，再得到零值与 `false`。

运行时无缓冲时走栈到栈直送，不经过 `buf`。这里只保留有缓冲路径；无缓冲可视为必须已有对端在等待才能立即完成的会合。

## 注脚

[^sudog]: `sudog` 是 runtime 里「某个 G 阻塞在同步原语上」的包装。channel 用它挂进 `sendq`/`recvq`；字段里带着 G 本身、数据指针，以及属于哪条 channel。
[^memmove]: `memmove` 按字节把一块内存拷到另一块；runtime 里的 `typedmemmove`/`sendDirect` 都靠它完成值的交接。本文不展开介绍。
[^ring]: 环形缓冲（ring buffer）用定长数组加读写下标模拟**队列**。下标走到末尾回到 0，不必移动已有元素。Go channel 的 `buf` 就是这种结构。
[^rendezvous]: 会合：一次传递要求发送方与接收方同时参与。无缓冲 channel 每次收发都是一次会合；有缓冲时，值可以先躺在 `buf` 里，双方不必同时在场。
