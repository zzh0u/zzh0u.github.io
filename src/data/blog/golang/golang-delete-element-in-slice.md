---
title: 'Golang 切片中删除元素'
pubDatetime: 2024-07-30
description: '关于在切片中删除元素时遇到的 Bug 以及解决方案'
author: 'zzh0u'
tags: ["技术","Golang","Debug"]
---

### 错误复现

先看复现代码：

```go
package main

import "fmt"

func main() {
    a := []int{1, 2, 3, 4, 5, 5, 6, 5, 7, 8, 9, 10}
    fmt.Println("First Slice: ", a)

    for i, value := range a {
        if value == 5 {
            a = append(a[:i], a[i+1:]...)
            fmt.Println("Index of deleted element: ", i)
            fmt.Println("Slice after delete: ", a)
        }
    }

    fmt.Println("Final Slice: ", a)
}
```

结果如下：

```bash
First Slice:  [1 2 3 4 5 5 6 5 7 8 9 10]
Index of deleted element:  4
Slice after delete:  [1 2 3 4 5 6 5 7 8 9 10]
Index of deleted element:  6
Slice after delete:  [1 2 3 4 5 6 7 8 9 10]
Final Slice:  [1 2 3 4 5 6 7 8 9 10]
```

### 问题分析

问题出在删除后的下标推进。

首先定义了一个含有若干重复 `5` 的切片，目标是删除其中所有值为 `5` 的元素。主要做法是遍历切片，对每个值为 `5` 的元素执行 `append(a[:i], a[i+1:]...)`，用前后两段拼回原切片。

这时候问题出现了，当找到一个值为 5 的元素时，我们试图通过 `append(a[:i], a[i+1:]...)` 来删除这个元素。但是，由于切片操作 a[:i] 和 a[i+1:] 都是在原始的 a 切片上进行的。当删除一个元素后，索引 i 后面所有的元素都会向前移动一个位置。这意味着在下一次循环迭代时，索引 i 将指向下一个 5，但由于索引已经改变，原来的 i+1 处的元素现在变成了 i 处的元素，导致这个 5 被跳过不被删除。

也就是说，当在循环中删除元素时，切片的长度会改变，这会影响后续迭代的索引。因此，删除元素后，循环中的索引可能会跳过一些元素或重复处理某些元素。

### 解决方案

#### `i` 回退

最直接的做法是：在执行完 `append(a[:i], a[i+1:]...)` 后再执行一次 `i--`，删除后下一次迭代仍检查**当前**索引处的元素，而不会跳过它。

#### 两个切片

可以新建一个切片，用于存储需要保留的所有元素，最后再给切片 `a` 赋值。

```go
package main

import "fmt"

func main() {
    a := []int{1, 2, 3, 4, 5, 5, 6, 5, 7, 8, 9, 10}
    fmt.Println("First Slice: ", a)

    var result []int
    for _, value := range a {
        if value != 5 {
            result = append(result, value)
        }
    }

    a = result
    fmt.Println("Final Slice: ", a)
}
```

这种方法有几个优点：

- 代码简洁，易于理解。
- 不在循环中修改切片，从而避免了索引问题。

但如果原切片很大，这种方法会额外占用一份内存。

#### 直接赋值

代码如下：

```go
package main

import "fmt"

func main() {
    a := []int{1, 2, 3, 4, 5, 5, 6, 5, 7, 8, 9, 10}

    i := 0
    for _, v := range a {
        if v != 5 {
            a[i] = v
            i++
        }
    }

    a = a[:i]
    fmt.Println("Final Slice: ", a)
}
```

这种方法直接在原切片上修改，避免了前一种方法额外新建切片带来的内存开销。

#### 逆序遍历

这种方法从后向前遍历，写法较少见，一般不推荐。

```go

package main

import "fmt"

func main() {
    a := []int{1, 2, 3, 4, 5, 5, 6, 5, 7, 8, 9, 10}

    for i := len(a) - 1; i >= 0; i-- {
        if a[i] == 5 {
            a = append(a[:i], a[i+1:]...)
        }
    }

    fmt.Println("Final Slice: ", a)
}
```

### 书影音

- 书
  - 读完：蛤蟆先生去看心理医生@罗伯特·戴博德｜★★★★☆

- 电影
  - 看完：谈判专家｜★★★☆☆

- 音乐
  - 在听：哭砂@陈粒&张杰｜★★★★☆
  - 在听：时候@苏运莹｜★★★★☆
