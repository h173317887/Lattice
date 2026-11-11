# Python 洋葱模型：从接口约束推导 compose_two

## 1. 问题的起点

在实现 Agent 的 Middleware 机制时，遇到了下面这段代码：

```python
def _chain_model_call_handlers(handlers):
    if not handlers:
        return None

    if len(handlers) == 1:
        return handlers[0]

    def compose_two(outer, inner):
        def composed(request, handler):

            def inner_handler(req):
                return inner(req, handler)

            return outer(request, inner_handler)

        return composed

    composed_handler = compose_two(
        handlers[-2],
        handlers[-1],
    )

    for h in reversed(handlers[:-2]):
        composed_handler = compose_two(h, composed_handler)

    return composed_handler
```

它的目标是将多个 Middleware 组合成一个函数，最终形成洋葱模型。

假设存在三个中间件：

```python
handlers = [handle_a, handle_b, handle_c]
```

组合后的调用关系应该是：

```text
handle_a
  └── handle_b
        └── handle_c
              └── 原始 handler
```

初次理解这段代码时，洋葱模型本身并不难，真正需要思考的是：

- 为什么需要两层嵌套函数？
- 为什么 `request` 必须逐级传递？
- 为什么 `handler` 可以直接通过闭包获取？
- 如何从接口约束出发，自己推导出 `compose_two`？

## 2. 先把组合结果手动展开

先不考虑 `compose_two` 如何实现。对于：

```python
handlers = [handle_a, handle_b, handle_c]
```

我最初的思路是，先组合 B 和 C：

```python
def result(request, handler):
    return handle_b(
        request,
        lambda req: handle_c(req, handler)
    )
```

然后再把 A 包裹到外层：

```python
def result_b(request, handler):
    return handle_a(
        request,
        lambda req: result(req, handler)
    )
```

最终返回 `result_b`。把 `result` 完全展开：

```python
def result_b(request, handler):
    return handle_a(
        request,
        lambda req: handle_b(
            req,
            lambda req: handle_c(req, handler)
        )
    )
```

这就是三个中间件最终的嵌套关系。

**函数组合阶段，只是在构造函数之间的调用关系，并没有真正执行中间件。**

只有调用：

```python
result_b(request, handler)
```

才会真正开始执行。

## 3. 如何自己推导 compose_two？

理解展开后的结果不难，但如果要求自己从零实现 `compose_two`，应该如何思考？

关键是从接口约束出发，而不是尝试直接拼接函数。

### 第一个约束：组合后的函数必须保持中间件接口

首先，每个中间件的接口都是：

```python
middleware(request, handler)
```

那么将两个中间件组合成一个新函数后，新函数也必须保持这个接口。

为什么？因为组合结果还需要参与下一轮组合。

```python
bc = compose_two(handle_b, handle_c)
abc = compose_two(handle_a, bc)
```

如果 `bc` 的接口和普通中间件不同，就不能继续作为下一次 `compose_two` 的输入。

因此，首先可以确定：

```python
def compose_two(outer, inner):
    def composed(request, handler):
        ...

    return composed
```

`composed` 的作用就是维持统一接口。

**组合操作具有封闭性：输入是中间件，输出仍然是符合相同接口的中间件。**

### 第二个约束：outer 必须能够控制下一层的执行

接下来考虑 `composed` 内部应该做什么。既然 `outer` 是外层中间件，就应该先把执行权交给它：

```python
def composed(request, handler):
    return outer(request, ...)
```

但第二个参数应该传什么？

按照中间件约定，`outer` 接收的第二个参数是一个可以调用下一层的函数：

```python
def handle_b(request, next_handler):
    print("B before")
    result = next_handler(request)
    print("B after")
    return result
```

这里 `next_handler` 只接收一个 `request` 参数。

但是 `inner` 是标准中间件，需要两个参数：

```python
inner(request, handler)
```

因此不能直接写成：

```python
outer(request, inner)
```

否则当 `outer` 执行 `next_handler(request)` 时，实际相当于 `inner(request)`，少了一个 `handler` 参数。

更本质的问题是：**我们还需要把外层 `composed` 接收到的 `handler` 传给 `inner`，但 `outer` 并不负责提供这个参数。**

### 第三个约束：适配 request 与 handler 的不同来源

此时已经知道：

```python
def composed(request, handler):
    return outer(request, ???)
```

`outer` 的第二个参数必须是函数。这个函数需要：

1. 接收 `outer` 在执行下一层时传入的 `request`。
2. 获取 `composed` 接收到的 `handler`。
3. 使用这两个参数调用 `inner`。

因此自然推导出：

```python
def composed(request, handler):
    def inner_handler(req):
        return inner(req, handler)

    return outer(request, inner_handler)
```

这里两个参数来源完全不同：

- `req`：`outer` 调用 `inner_handler(req)` 时传入。
- `handler`：`inner_handler` 通过闭包从 `composed` 的作用域获取。
- `inner`：同样通过闭包，从 `compose_two` 的作用域获取。

为什么要让 `request` 逐级传递？因为每个 Middleware 都可能修改或者替换请求：

```python
def handle_b(request, next_handler):
    new_request = transform(request)
    return next_handler(new_request)
```

如果下一层直接获取最初的 `request`，前面中间件的修改就无法传递下去。

而 `handler` 在这个组合模型中，是当前 `composed` 接收到的下游执行函数，不需要让 `outer` 负责再次传递。

所以这里形成了两个不同的数据传递机制：

**`request` 通过函数参数逐级传递，`handler` 通过闭包捕获。**

这里并不是说“函数引用无法传参数”，而是 **`outer` 只会按自己的接口调用一个单参数函数，因此需要一个适配函数替 `inner` 补齐第二个参数**。

### 第四步：得到完整的 compose_two

到这里，可以自然写出：

```python
def compose_two(outer, inner):
    def composed(request, handler):
        def inner_handler(req):
            return inner(req, handler)

        return outer(request, inner_handler)

    return composed
```

其中：

- `compose_two`：负责组合两个中间件。
- `composed`：保持中间件的统一接口。
- `inner_handler`：将双参数的内层中间件适配为单参数的下一层函数。
- `outer`：决定是否、何时以及如何调用下一层。

也可以使用 `lambda` 简写：

```python
def compose_two(outer, inner):
    def composed(request, handler):
        return outer(
            request,
            lambda req: inner(req, handler)
        )

    return composed
```

这两种写法在当前场景下等价。`lambda` 的作用是定义一个新的匿名函数，并不是直接执行 `inner`。

## 4. 从两个中间件扩展到任意多个

解决了 `compose_two`，接下来只需要不断组合：

```python
handlers = [handle_a, handle_b, handle_c]

bc = compose_two(handle_b, handle_c)
abc = compose_two(handle_a, bc)
```

因此最终得到：

```python
abc = compose_two(
    handle_a,
    compose_two(handle_b, handle_c)
)
```

由此可以看出，组合过程本质上是从右向左的归约：

```python
composed_handler = compose_two(
    handlers[-2],
    handlers[-1],
)

for h in reversed(handlers[:-2]):
    composed_handler = compose_two(h, composed_handler)
```

对于 `[A, B, C, D]`：

```text
第一步：compose(C, D)
第二步：compose(B, CD)
第三步：compose(A, BCD)

最终：A(B(C(D)))
```

虽然是从右向左**组合**，但在各层正常调用下一层的情况下，运行时仍然是从左向右进入中间件。

## 5. 用完整实例验证执行过程

```python
def handle_a(request, next_handler):
    print("A before")
    result = next_handler(request + " -> A")
    print("A after")
    return result


def handle_b(request, next_handler):
    print("B before")
    result = next_handler(request + " -> B")
    print("B after")
    return result


def handle_c(request, next_handler):
    print("C before")
    result = next_handler(request + " -> C")
    print("C after")
    return result


def final_handler(request):
    print("最终 request:", request)
    return "执行成功"


def compose_two(outer, inner):
    def composed(request, handler):
        def inner_handler(req):
            return inner(req, handler)

        return outer(request, inner_handler)

    return composed


composed = compose_two(
    handle_a,
    compose_two(handle_b, handle_c)
)

result = composed("start", final_handler)
print(result)
```

执行结果：

```text
A before
B before
C before
最终 request: start -> A -> B -> C
C after
B after
A after
执行成功
```

这里可以清楚看到两个现象。

**一是 request 确实经过了逐级修改：**

```text
start
  ↓
start -> A
  ↓
start -> A -> B
  ↓
start -> A -> B -> C
```

**二是函数执行具有嵌套结构：**

```text
A before
  B before
    C before
      final_handler
    C after
  B after
A after
```

这就是洋葱模型的执行特征。

不过需要注意，`outer` 不一定必须执行 `next_handler`。它可以跳过下一层，也可以多次调用下一层。因此，完整的洋葱执行过程建立在各层中间件都正常调用下一层的前提下。

## 6. 最后的理解

今天真正值得沉淀的，并不是记住 `compose_two` 的代码，而是它的推导过程。

起初，我知道中间件需要形成嵌套调用，却不确定为什么要有 `composed` 和 `inner_handler` 两层函数。

后来发现，沿着接口约束思考即可：

1. 组合后的结果还要继续参与组合，所以必须保持中间件的统一接口。
2. 外层中间件需要掌握下一层的调用权，所以必须为它提供一个可调用的函数。
3. 内层中间件需要两个参数，但外层只负责传递 `request`，因此必须进行参数适配。
4. `request` 需要逐级传递，以保留各层中间件的修改；`handler` 则可以通过闭包获取。
5. 解决两个中间件的组合后，再通过从右向左的归约扩展到任意数量。

整个过程的核心是三个概念：

**统一接口、高阶函数、闭包。**

洋葱模型并不是 Python 特有的机制，也不是某种特殊的语法能力。它本质上是利用高阶函数和闭包，将多个函数组织成可控制执行顺序的嵌套调用结构。

**理解一个抽象结构如何运行，与能够根据设计约束从零构造这个结构，是两个不同的层次。**

前者侧重追踪执行流程，后者则需要准确识别函数接口、参数来源、作用域和执行时机。

这也是今天反复推导 `compose_two` 最有价值的收获。
