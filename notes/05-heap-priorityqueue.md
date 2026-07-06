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

### Top K Frequent Elements

题目：给一个整数数组 `nums` 和整数 `k`，返回出现频率最高的 `k` 个元素。

例如：

```java
nums = [1,2,2,3,3,3], k = 2
```

频率是：

```text
1 -> 1
2 -> 2
3 -> 3
```

答案可以是：

```text
[2, 3]
```

这道题的关键不是直接把数组放进堆。直接放进堆只能按数字大小排序，不能知道每个数字出现了几次。

所以第一步一定是用 `HashMap` 统计频率：

```text
数字 -> 出现次数
```

然后再决定怎么从这些频率里选出前 `k` 个。

常见做法：

- `HashMap + 排序`
- `HashMap + 最大堆`
- `HashMap + 最小堆`
- `HashMap + 桶排序`

#### 为什么不是只用 HashMap？

`HashMap` 只能告诉我们每个数字出现几次：

```text
1 -> 1
2 -> 2
3 -> 3
```

但是它不会自动告诉我们“频率最高的 k 个是谁”。所以还需要排序、堆或者桶排序来做筛选。

可以这样理解：

```text
HashMap：统计分数
排序/堆：选出前 k 名
```

#### 为什么不用 values()？

不要只取：

```java
count.values()
```

因为 `values()` 得到的是频率，不是原来的数字。

例如：

```text
7 -> 2
8 -> 3
9 -> 1
```

`count.values()` 得到：

```text
[2, 3, 1]
```

这些是出现次数，不是答案里的数字。题目要返回的是 `7、8、9` 这些 key。

所以一般取：

```java
count.keySet()
```

或者：

```java
count.entrySet()
```

#### 能不能倒过来：频率 -> 数字？

可以，但不能写成：

```java
Map<Integer, Integer> freqToNum = new HashMap<>();
```

因为多个数字可能有相同频率：

```text
1 -> 2
2 -> 2
3 -> 1
```

如果倒过来写成：

```text
2 -> 1
2 -> 2
1 -> 3
```

`HashMap` 的 key 不能重复，后面的 `2 -> 2` 会覆盖前面的 `2 -> 1`。

所以如果要倒过来，应该是：

```java
Map<Integer, List<Integer>> freqToNums = new HashMap<>();
```

也就是：

```text
频率 -> 拥有这个频率的一组数字
```

这其实就是桶排序的思路。

#### 做法一：HashMap + 排序

这是最直观的做法。

思路：

```text
1. 用 HashMap 统计频率
2. 把所有 key 放进 List
3. 按 key 对应的频率从大到小排序
4. 取前 k 个
```

不用 lambda 的写法：

```java
import java.util.*;

class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        Map<Integer, Integer> count = new HashMap<>();

        for (int num : nums) {
            count.put(num, count.getOrDefault(num, 0) + 1);
        }

        List<Integer> list = new ArrayList<>(count.keySet());

        Collections.sort(list, new Comparator<Integer>() {
            @Override
            public int compare(Integer a, Integer b) {
                return count.get(b) - count.get(a);
            }
        });

        int[] res = new int[k];

        for (int i = 0; i < k; i++) {
            res[i] = list.get(i);
        }

        return res;
    }
}
```

这段比较器：

```java
public int compare(Integer a, Integer b) {
    return count.get(b) - count.get(a);
}
```

意思是按出现次数从大到小排序。

简写成 lambda：

```java
list.sort((a, b) -> count.get(b) - count.get(a));
```

更稳妥的写法：

```java
list.sort((a, b) -> Integer.compare(count.get(b), count.get(a)));
```

#### 做法二：HashMap + 最大堆

最大堆更直观：频率越高，越靠近堆顶，然后连续 `poll()` 出 `k` 次。

```java
import java.util.*;

class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        Map<Integer, Integer> count = new HashMap<>();

        for (int num : nums) {
            count.put(num, count.getOrDefault(num, 0) + 1);
        }

        PriorityQueue<Integer> maxHeap = new PriorityQueue<>(new Comparator<Integer>() {
            @Override
            public int compare(Integer a, Integer b) {
                return count.get(b) - count.get(a);
            }
        });

        for (Integer num : count.keySet()) {
            maxHeap.offer(num);
        }

        int[] res = new int[k];

        for (int i = 0; i < k; i++) {
            res[i] = maxHeap.poll();
        }

        return res;
    }
}
```

简写成 lambda：

```java
PriorityQueue<Integer> maxHeap =
    new PriorityQueue<>((a, b) -> count.get(b) - count.get(a));
```

更稳妥的写法：

```java
PriorityQueue<Integer> maxHeap =
    new PriorityQueue<>((a, b) -> Integer.compare(count.get(b), count.get(a)));
```

注意：堆里放的是 key，不是 value。

例如：

```text
1 -> 2
2 -> 3
3 -> 1
```

放进堆的是：

```text
1, 2, 3
```

不是：

```text
2, 3, 1
```

比较的时候才通过 `count.get(num)` 查频率。

所以可以记：

```text
堆里存 key
比较看 value
poll 出来的还是 key
```

比如比较 `1` 和 `2`：

```java
count.get(1) = 2
count.get(2) = 3
```

因为 `2` 的频率更高，所以数字 `2` 会排在更前面。

#### 做法三：HashMap + 大小为 k 的最小堆

最小堆的作用是：只保留当前频率最高的 `k` 个数字。

堆顶是这 `k` 个里面频率最低的那个。一旦堆的大小超过 `k`，就把堆顶弹出去。

```java
import java.util.*;

class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        Map<Integer, Integer> count = new HashMap<>();

        for (int num : nums) {
            count.put(num, count.getOrDefault(num, 0) + 1);
        }

        PriorityQueue<Integer> minHeap = new PriorityQueue<>(new Comparator<Integer>() {
            @Override
            public int compare(Integer a, Integer b) {
                return count.get(a) - count.get(b);
            }
        });

        for (Integer num : count.keySet()) {
            minHeap.offer(num);

            if (minHeap.size() > k) {
                minHeap.poll();
            }
        }

        int[] res = new int[k];

        for (int i = 0; i < k; i++) {
            res[i] = minHeap.poll();
        }

        return res;
    }
}
```

这里是小顶堆：

```java
public int compare(Integer a, Integer b) {
    return count.get(a) - count.get(b);
}
```

频率小的在堆顶。超过 `k` 时弹出堆顶，就是把当前频率最低的候选答案踢出去。

#### 排序、最大堆、最小堆区别

`HashMap + 排序`：

```text
把所有不同数字都按频率排好，再取前 k 个
```

`HashMap + 最大堆`：

```text
把所有不同数字都放进最大堆，再 poll k 次
```

`HashMap + 最小堆`：

```text
堆里最多只保留 k 个，超过 k 就弹出频率最低的
```

排序和最大堆都比较直观，最小堆在 `k` 很小的时候更省。

#### 时空复杂度

如果统一用 `n` 表示数组长度：

```text
HashMap + 排序：
时间 O(n log n)
空间 O(n)

HashMap + 最大堆：
时间 O(n log n)
空间 O(n)

HashMap + 最小堆：
时间 O(n log k)
空间 O(n)

HashMap + 桶排序：
时间 O(n)
空间 O(n)
```

可以先这样记：

```text
最大堆：全放进去，所以 O(n log n)
最小堆：只保留 k 个，所以 O(n log k)
排序：全部排序，所以 O(n log n)
桶排序：按频率分桶，所以 O(n)
```

更严格地说，如果 `m` 是不同数字的个数：

```text
最大堆：O(n + m log m + k log m)
最小堆：O(n + m log k)
排序：O(n + m log m)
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
