# LeetCode Java Notes

这是一份面向 LeetCode 刷题的 Java 知识点笔记，合并整理自 `LeetcodePoints` 和 `Leetcode-Key-Points` 两个仓库。

内容以常见 Java API 和刷题高频数据结构为主线，覆盖数组、集合、哈希表、栈、队列、堆、字符串和回溯。整理时保留了详细示例，也把容易混淆的短记忆点和踩坑提醒合并到对应章节。

## 目录

- [Array / ArrayList](#array--arraylist)
- [HashMap](#hashmap)
- [HashSet](#hashset)
- [Stack / Queue](#stack--queue)
- [Heap / PriorityQueue](#heap--priorityqueue)
- [String / StringBuilder](#string--stringbuilder)
- [DFS / Backtracking](#dfs--backtracking)

## Array / ArrayList

### 创建并初始化数组

```java
int[] arr = new int[]{1, 2, 3};
int[] arr2 = {1, 2, 3};
```

数组大小固定，适合长度已知的场景。

### 创建 ArrayList

```java
import java.util.ArrayList;

ArrayList<Integer> arr = new ArrayList<>();
arr.add(1);
arr.add(2);
arr.add(3);

System.out.println(arr.get(0)); // 1
System.out.println(arr.size()); // 3
```

`ArrayList` 是动态数组，长度可以改变；读取用 `get(index)`，修改用 `set(index, value)`。

### ArrayList 内部交换

`ArrayList` 不能像数组一样写 `arr[i] = temp`，需要用 `get()` 和 `set()`。

```java
int temp = list.get(l);
list.set(l, list.get(r));
list.set(r, temp);
```

### 比较数组内容

```java
import java.util.Arrays;

int[] arr1 = {1, 2, 3};
int[] arr2 = {1, 2, 3};

System.out.println(Arrays.equals(arr1, arr2)); // true
```

`Arrays.equals(arr1, arr2)` 比较的是数组内容；直接用 `arr1 == arr2` 比较的是引用地址。

### Arrays.asList()

```java
import java.util.Arrays;
import java.util.List;
import java.util.ArrayList;

List<Integer> fixedList = Arrays.asList(1, 2, 3);
// fixedList.add(4); // UnsupportedOperationException

List<Integer> list = new ArrayList<>(Arrays.asList(1, 2, 3));
list.add(4); // ok
```

`Arrays.asList()` 返回固定大小列表，不能 `add/remove`。如果需要可变列表，外面再包一层 `new ArrayList<>(...)`。

### 数组拷贝和截取

```java
import java.util.Arrays;

int[] nums = {10, 20, 30, 40, 50};
int[] firstThree = Arrays.copyOf(nums, 3); // [10, 20, 30]
```

也可以用 `System.arraycopy()` 高效复制：

```java
int[] nums = {10, 20, 30, 40, 50};
int[] res = new int[3];

System.arraycopy(nums, 0, res, 0, 3);
System.out.println(Arrays.toString(res)); // [10, 20, 30]
```

参数含义：

- `src`：源数组
- `srcPos`：源数组起始位置
- `dest`：目标数组
- `destPos`：目标数组起始位置
- `length`：复制元素个数

### for-each 和普通 for 的区别

普通 `for` 可以通过下标修改数组元素；增强 `for` 拿到的是值或引用的拷贝，不能替换数组里的元素。

```java
int[] nums = {1, 2, 3};

for (int x : nums) {
    x = 10;
}
System.out.println(Arrays.toString(nums)); // [1, 2, 3]

for (int i = 0; i < nums.length; i++) {
    nums[i] = 10;
}
System.out.println(Arrays.toString(nums)); // [10, 10, 10]
```

对象数组里，增强 `for` 可以修改对象内部状态，但不能替换数组中的对象引用。

## HashMap

### 创建 HashMap

```java
import java.util.HashMap;
import java.util.Map;

Map<String, Integer> map = new HashMap<>();
map.put("Apple", 3);
map.put("Banana", 5);
```

`HashMap` 存储键值对，允许 `null` 键和值，默认不保证顺序。

### 常用方法

```java
map.put("A", 10);              // 添加或更新
map.get("A");                  // 根据 key 获取 value
map.remove("A");               // 删除 key 对应键值对
map.containsKey("A");          // 是否包含 key
map.containsValue(10);         // 是否包含 value
map.keySet();                  // 所有 key
map.values();                  // 所有 value
map.entrySet();                // 所有键值对
```

注意：`HashMap` 没有“通过 value 直接返回 key”的方法。如果确实要找，只能遍历 `entrySet()`。

### getOrDefault 计数模板

```java
Map<String, Integer> count = new HashMap<>();

for (String s : words) {
    count.put(s, count.getOrDefault(s, 0) + 1);
}
```

含义：

- 如果 `s` 出现过，取原来的次数并加 1。
- 如果 `s` 没出现过，默认值是 0，加 1 后变成 1。

### 遍历 key / value / entry

```java
for (String key : map.keySet()) {
    System.out.println(key);
}

for (Integer value : map.values()) {
    System.out.println(value);
}

for (Map.Entry<String, Integer> entry : map.entrySet()) {
    String key = entry.getKey();
    Integer value = entry.getValue();
    System.out.println("Key: " + key + ", Value: " + value);
}
```

记忆点：

- 所有 key 的集合：`keySet()`
- 所有 value 的集合：`values()`
- 遍历键值对：`entrySet()`
- 从 entry 中取值：`entry.getKey()` / `entry.getValue()`

### entrySet 和堆结合

常见于 Top K 高频元素：遍历 `HashMap` 的频次表，用小顶堆维护最大的 `k` 个元素。

```java
PriorityQueue<Map.Entry<Integer, Integer>> minHeap =
    new PriorityQueue<>(Comparator.comparingInt(Map.Entry::getValue));

for (Map.Entry<Integer, Integer> entry : map.entrySet()) {
    minHeap.offer(entry);
    if (minHeap.size() > k) {
        minHeap.poll();
    }
}
```

## HashSet

### 创建 HashSet

```java
import java.util.HashSet;

HashSet<Integer> set = new HashSet<>();
set.add(1);
set.add(2);
set.add(2);

System.out.println(set.contains(2)); // true
System.out.println(set.size());      // 2
```

`HashSet` 适合去重和快速查找，不允许重复元素，不保证顺序，也不能通过下标访问。

### 常用方法

| 方法 | 说明 |
| --- | --- |
| `add(E e)` | 添加元素，自动去重 |
| `remove(E e)` | 删除元素 |
| `contains(E e)` | 判断元素是否存在 |
| `size()` | 获取集合大小 |
| `clear()` | 清空集合 |
| `addAll(Collection<? extends E> c)` | 并集 |
| `retainAll(Collection<?> c)` | 交集 |
| `removeAll(Collection<?> c)` | 差集 |

平均时间复杂度通常是 `O(1)`；哈希冲突严重时最坏可能到 `O(n)`。

### 遍历 HashSet

```java
for (int num : set) {
    System.out.println(num);
}

var iterator = set.iterator();
while (iterator.hasNext()) {
    System.out.println(iterator.next());
}
```

不能写 `set.get(0)`，因为 `HashSet` 没有索引。

## Stack / Queue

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

## Heap / PriorityQueue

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

## String / StringBuilder

### 字符串长度

```java
String s = "Hello";
int len = s.length();
```

### charAt()

```java
String word = "Hello";
char c = word.charAt(1); // 'e'
```

索引从 0 开始。

### substring()

```java
String s = "abcdef";
String sub1 = s.substring(2);    // "cdef"
String sub2 = s.substring(2, 6); // "cdef"
```

重点：`substring(2, 6)` 截取索引 `[2, 6)`，也就是包含 2，不包含 6。

### StringBuilder

```java
StringBuilder sb = new StringBuilder();
sb.append("Hello");
sb.append(" ");
sb.append("World");

String result = sb.toString();
```

频繁拼接字符串时用 `StringBuilder`，最后用 `toString()` 转成 `String`。

### String 和 char[] 互转

```java
String word = "hello";
char[] arr = word.toCharArray();

String s1 = new String(arr);
String s2 = new String(arr, 0, 4); // "hell"
```

记忆：

- `StringBuilder` 转 `String`：`toString()`
- `char[]` 转 `String`：`new String(char[])`
- `String` 转 `char[]`：`toCharArray()`

### Character 常用方法

```java
Character.isLetterOrDigit(c);
Character.toLowerCase(c);
Character.toUpperCase(c);
```

常用于回文串、过滤非字母数字、忽略大小写等题目。

## DFS / Backtracking

### 什么时候需要 startIndex

如果是在同一个集合里求组合，通常需要 `startIndex`，用来避免重复使用前面的元素，并保证组合不重复。

例子：

- 组合问题
- 组合总和类问题中，每一层从当前位置或下一个位置继续选择

典型模板：

```java
void backtrack(int[] nums, int startIndex, List<Integer> path) {
    result.add(new ArrayList<>(path));

    for (int i = startIndex; i < nums.length; i++) {
        path.add(nums[i]);
        backtrack(nums, i + 1, path);
        path.remove(path.size() - 1);
    }
}
```

如果是多个集合之间分别取元素，各集合互不影响，通常不需要 `startIndex`，而是用层数或位置 `index` 表示当前处理到第几个集合。

例子：电话号码的字母组合。

```java
void backtrack(String digits, int index, StringBuilder path) {
    if (index == digits.length()) {
        result.add(path.toString());
        return;
    }

    String letters = map[digits.charAt(index) - '0'];
    for (char c : letters.toCharArray()) {
        path.append(c);
        backtrack(digits, index + 1, path);
        path.deleteCharAt(path.length() - 1);
    }
}
```

记忆：

- 同一个集合里选组合：通常用 `startIndex`
- 多个集合逐层选择：通常用 `index`
- 回溯三件套：做选择、递归、撤销选择
