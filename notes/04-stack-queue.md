# Stack / Queue

### Stack

```java
import java.util.Stack;

Stack<Integer> stack = new Stack<>();
stack.push(1);
stack.push(2);

int top = stack.peek();
int value = stack.pop();
```

常用方法：

- `push(x)`：入栈
- `pop()`：弹出栈顶
- `peek()`：查看栈顶但不移除

注意：栈为空时不要直接 `peek()` 或 `pop()`，要先判断 `stack.isEmpty()`。

### Queue

```java
import java.util.ArrayDeque;
import java.util.Queue;

Queue<Integer> queue = new ArrayDeque<>();
queue.offer(1);
queue.offer(2);

int head = queue.peek();
int value = queue.poll();
```

常用方法：

- `offer(x)`：入队
- `poll()`：出队
- `peek()`：查看队首但不移除

LeetCode 中写队列优先用 `offer/poll/peek`。不要把普通队列和栈的 `push/pop` 混起来。
