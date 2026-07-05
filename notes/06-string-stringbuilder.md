# String / StringBuilder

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
