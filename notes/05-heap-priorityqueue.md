# Heap / PriorityQueue

### PriorityQueue 基础

`PriorityQueue` 默认是小顶堆。堆顶元素可以用 `peek()` 查看，用 `poll()` 移除。

```java
import java.util.PriorityQueue;

PriorityQueue<Integer> minHeap = new PriorityQueue<>();
minHeap.offer(3);
minHeap.offer(1);
minHeap.offer(2);

System.out.println(minHeap.peek()); // 1
System.out.println(minHeap.poll()); // 1
```

注意：`PriorityQueue` 是队列接口，移除堆顶用 `poll()`，不是 `pop()`。

### 小顶堆和大顶堆模板

```java
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());
```

也可以用 lambda：

```java
PriorityQueue<Integer> minHeap = new PriorityQueue<>((a, b) -> a - b);
PriorityQueue<Integer> maxHeap = new PriorityQueue<>((a, b) -> b - a);
```

如果是数组或对象，按某个字段排序：

```java
PriorityQueue<int[]> maxHeap = new PriorityQueue<>((a, b) -> b[1] - a[1]);
PriorityQueue<int[]> minHeap = new PriorityQueue<>((a, b) -> a[1] - b[1]);
```

更稳妥的写法是避免整数溢出：

```java
PriorityQueue<int[]> maxHeap =
    new PriorityQueue<>((a, b) -> Integer.compare(b[1], a[1]));

PriorityQueue<int[]> minHeap =
    new PriorityQueue<>((a, b) -> Integer.compare(a[1], b[1]));
```

记忆：

- 小顶堆：默认 / `(a, b) -> a - b`
- 大顶堆：`Comparator.reverseOrder()` / `(a, b) -> b - a`

### 按 Map.Entry 的 value 排序

```java
PriorityQueue<Map.Entry<Integer, Integer>> minHeap =
    new PriorityQueue<>(Comparator.comparingInt(Map.Entry::getValue));

PriorityQueue<Map.Entry<Integer, Integer>> maxHeap =
    new PriorityQueue<>((a, b) -> b.getValue() - a.getValue());
```

示例：

```java
Map<Integer, Integer> map = new HashMap<>();
map.put(1, 10);
map.put(2, 5);
map.put(3, 20);

PriorityQueue<Map.Entry<Integer, Integer>> minHeap =
    new PriorityQueue<>(Comparator.comparingInt(Map.Entry::getValue));

for (Map.Entry<Integer, Integer> entry : map.entrySet()) {
    minHeap.offer(entry);
}

System.out.println(minHeap.peek().getKey());   // 2
System.out.println(minHeap.peek().getValue()); // 5
```

### 按字符串长度排序

```java
PriorityQueue<String> minStrHeap =
    new PriorityQueue<>(Comparator.comparingInt(String::length));

PriorityQueue<String> maxStrHeap =
    new PriorityQueue<>((a, b) -> b.length() - a.length());
```

### 按自定义对象排序

```java
class Person {
    String name;
    int age;

    Person(String name, int age) {
        this.name = name;
        this.age = age;
    }
}

PriorityQueue<Person> minAgeHeap =
    new PriorityQueue<>(Comparator.comparingInt(p -> p.age));

PriorityQueue<Person> maxAgeHeap =
    new PriorityQueue<>((a, b) -> b.age - a.age);
```
