# HashSet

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
