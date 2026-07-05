# DFS / Backtracking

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
