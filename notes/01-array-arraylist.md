# Array / ArrayList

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
