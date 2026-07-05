# HashMap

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
