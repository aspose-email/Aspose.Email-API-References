---
title: "ImapMessageFlags"
second_title: "Aspose.Email for Java API 参考"
description: "表示与该消息关联的标志。"
type: docs
weight: 332
url: /zh/java/com.aspose.email/imapmessageflags/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable
```
public class ImapMessageFlags implements System.IEquatable<ImapMessageFlags>
```

表示与该消息关联的标志。
## 方法

| 方法 | 描述 |
| --- | --- |
| [bitwiseAnd(ImapMessageFlags a, ImapMessageFlags b)](#bitwiseAnd-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-) | 实现运算符 &。 |
| [bitwiseOr(ImapMessageFlags a, ImapMessageFlags b)](#bitwiseOr-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-) | Implements the operator | . |
| [bitwiseOr(ImapMessageFlags a, String b)](#bitwiseOr-com.aspose.email.ImapMessageFlags-java.lang.String-) | Implements the operator | . |
| [bitwiseOr(String a, ImapMessageFlags b)](#bitwiseOr-java.lang.String-com.aspose.email.ImapMessageFlags-) | Implements the operator | . |
| [equals(ImapMessageFlags other)](#equals-com.aspose.email.ImapMessageFlags-) | 确定指定的对象是否等于当前对象。 |
| [equals(Object obj)](#equals-java.lang.Object-) | 确定指定的对象是否等于此实例。 |
| [getAnswered()](#getAnswered--) | 消息已被回复。 |
| [getClass()](#getClass--) |  |
| [getDeleted()](#getDeleted--) | 消息已被标记为"已删除"，将在后续 EXPUNGE 时移除。 |
| [getDraft()](#getDraft--) | 消息已被标记为草稿。 |
| [getEmpty()](#getEmpty--) | 标志未设置 |
| [getFlagged()](#getFlagged--) | 消息已被标记为"已标记"，以示紧急/特殊关注。 |
| [getRecent()](#getRecent--) | 消息已"最近"到达此邮箱。 |
| [hasFlag(ImapMessageFlags what)](#hasFlag-com.aspose.email.ImapMessageFlags-) | 如果 "who" 包含 "flag" 则返回 true。 |
| [hashCode()](#hashCode--) | 返回此实例的哈希码。 |
| [isEmpty()](#isEmpty--) | 确定此实例是否为空。 |
| [isRead()](#isRead--) | 消息已被读取。 |
| [keyword(String flag)](#keyword-java.lang.String-) | 消息已被自定义标记。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [op_BitwiseAnd(ImapMessageFlags a, ImapMessageFlags b)](#op-BitwiseAnd-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-) | 实现运算符 &。 |
| [op_BitwiseOr(ImapMessageFlags a, ImapMessageFlags b)](#op-BitwiseOr-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-) | Implements the operator | . |
| [op_BitwiseOr(ImapMessageFlags a, String b)](#op-BitwiseOr-com.aspose.email.ImapMessageFlags-java.lang.String-) | Implements the operator | . |
| [op_BitwiseOr(String a, ImapMessageFlags b)](#op-BitwiseOr-java.lang.String-com.aspose.email.ImapMessageFlags-) | Implements the operator | . |
| [op_Equality(ImapMessageFlags a, ImapMessageFlags b)](#op-Equality-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-) | 实现运算符 ==。 |
| [op_Inequality(ImapMessageFlags a, ImapMessageFlags b)](#op-Inequality-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-) | 实现运算符 !=。 |
| [split()](#split--) | 拆分为数组。 |
| [toString()](#toString--) | 返回表示此实例的字符串。 |
| [to_ImapMessageFlags(String type)](#to-ImapMessageFlags-java.lang.String-) | 执行从 long 到 [ImapMessageFlags](../../com.aspose.email/imapmessageflags) 的隐式转换。 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### bitwiseAnd(ImapMessageFlags a, ImapMessageFlags b) {#bitwiseAnd-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-}
```
public static ImapMessageFlags bitwiseAnd(ImapMessageFlags a, ImapMessageFlags b)
```


实现运算符 &。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| a | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | 第一组 IMAP 消息标志。 |
| b | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | 第二组 IMAP 消息标志。 |

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags) - The result of the operator.
### bitwiseOr(ImapMessageFlags a, ImapMessageFlags b) {#bitwiseOr-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-}
```
public static ImapMessageFlags bitwiseOr(ImapMessageFlags a, ImapMessageFlags b)
```


实现运算符 |。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| a | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | 第一组 IMAP 消息标志。 |
| b | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | 第二组 IMAP 消息标志。 |

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags) - The result of the operator.
### bitwiseOr(ImapMessageFlags a, String b) {#bitwiseOr-com.aspose.email.ImapMessageFlags-java.lang.String-}
```
public static ImapMessageFlags bitwiseOr(ImapMessageFlags a, String b)
```


实现运算符 |。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| a | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | 第一组 IMAP 消息标志。 |
| b | java.lang.String | 第二组 IMAP 消息标志。 |

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags) - The result of the operator.
### bitwiseOr(String a, ImapMessageFlags b) {#bitwiseOr-java.lang.String-com.aspose.email.ImapMessageFlags-}
```
public static ImapMessageFlags bitwiseOr(String a, ImapMessageFlags b)
```


实现运算符 |。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| a | java.lang.String | 第一组 IMAP 消息标志。 |
| b | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | 第二组 IMAP 消息标志。 |

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags) - The result of the operator.
### equals(ImapMessageFlags other) {#equals-com.aspose.email.ImapMessageFlags-}
```
public boolean equals(ImapMessageFlags other)
```


确定指定的对象是否等于当前对象。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| other | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | 用于与当前对象比较的对象。 |

**Returns:**
boolean - 如果指定的对象等于当前对象，则为 true；否则为 false。
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


确定指定的对象是否等于此实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj | java.lang.Object | 用于与此实例比较的对象。 |

**Returns:**
boolean - 如果指定的对象等于此实例则为 true；否则为 false。
### getAnswered() {#getAnswered--}
```
public static ImapMessageFlags getAnswered()
```


消息已被回复。

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDeleted() {#getDeleted--}
```
public static ImapMessageFlags getDeleted()
```


消息已被标记为"已删除"，将在后续 EXPUNGE 时移除。

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags)
### getDraft() {#getDraft--}
```
public static ImapMessageFlags getDraft()
```


消息已被标记为草稿。

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags)
### getEmpty() {#getEmpty--}
```
public static ImapMessageFlags getEmpty()
```


标志未设置

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags)
### getFlagged() {#getFlagged--}
```
public static ImapMessageFlags getFlagged()
```


消息已被标记为"已标记"，以示紧急/特殊关注。

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags)
### getRecent() {#getRecent--}
```
public static ImapMessageFlags getRecent()
```


消息已"最近"到达此邮箱。

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags)
### hasFlag(ImapMessageFlags what) {#hasFlag-com.aspose.email.ImapMessageFlags-}
```
public final boolean hasFlag(ImapMessageFlags what)
```


如果 "who" 包含 "flag" 则返回 true。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| what | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | IMAP 消息标志 |

**Returns:**
布尔 -
### hashCode() {#hashCode--}
```
public int hashCode()
```


返回此实例的哈希码。

**Returns:**
int - 适用于哈希算法和哈希表等数据结构的此实例的哈希码。
### isEmpty() {#isEmpty--}
```
public final boolean isEmpty()
```


确定此实例是否为空。

**Returns:**
布尔型 - 如果此实例为空则为 true；否则为 false。
### isRead() {#isRead--}
```
public static ImapMessageFlags isRead()
```


消息已被读取。

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags)
### keyword(String flag) {#keyword-java.lang.String-}
```
public static ImapMessageFlags keyword(String flag)
```


消息已被自定义标记。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 标志 | java.lang.String |  |

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags)
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### op_BitwiseAnd(ImapMessageFlags a, ImapMessageFlags b) {#op-BitwiseAnd-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-}
```
public static ImapMessageFlags op_BitwiseAnd(ImapMessageFlags a, ImapMessageFlags b)
```


实现运算符 &。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| a | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | 第一组 IMAP 消息标志。 |
| b | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | 第二组 IMAP 消息标志。 |

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags) - The result of the operator.
### op_BitwiseOr(ImapMessageFlags a, ImapMessageFlags b) {#op-BitwiseOr-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-}
```
public static ImapMessageFlags op_BitwiseOr(ImapMessageFlags a, ImapMessageFlags b)
```


实现运算符 |。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| a | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | 第一组 IMAP 消息标志。 |
| b | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | 第二组 IMAP 消息标志。 |

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags) - The result of the operator.
### op_BitwiseOr(ImapMessageFlags a, String b) {#op-BitwiseOr-com.aspose.email.ImapMessageFlags-java.lang.String-}
```
public static ImapMessageFlags op_BitwiseOr(ImapMessageFlags a, String b)
```


实现运算符 |。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| a | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | 第一组 IMAP 消息标志。 |
| b | java.lang.String | 第二组 IMAP 消息标志。 |

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags) - The result of the operator.
### op_BitwiseOr(String a, ImapMessageFlags b) {#op-BitwiseOr-java.lang.String-com.aspose.email.ImapMessageFlags-}
```
public static ImapMessageFlags op_BitwiseOr(String a, ImapMessageFlags b)
```


实现运算符 |。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| a | java.lang.String | 第一组 IMAP 消息标志。 |
| b | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | 第二组 IMAP 消息标志。 |

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags) - The result of the operator.
### op_Equality(ImapMessageFlags a, ImapMessageFlags b) {#op-Equality-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-}
```
public static boolean op_Equality(ImapMessageFlags a, ImapMessageFlags b)
```


实现运算符 ==。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| a | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | 第一组 IMAP 消息标志。 |
| b | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | 第二组 IMAP 消息标志。 |

**Returns:**
boolean - 运算符的结果。
### op_Inequality(ImapMessageFlags a, ImapMessageFlags b) {#op-Inequality-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-}
```
public static boolean op_Inequality(ImapMessageFlags a, ImapMessageFlags b)
```


实现运算符 !=。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| a | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | 第一组 IMAP 消息标志。 |
| b | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | 第二组 IMAP 消息标志。 |

**Returns:**
boolean - 运算符的结果。
### split() {#split--}
```
public final ImapMessageFlags[] split()
```


拆分为数组。

**Returns:**
com.aspose.email.ImapMessageFlags[]
### toString() {#toString--}
```
public String toString()
```


返回表示此实例的字符串。

**Returns:**
java.lang.String - 表示此实例的 String。
### to_ImapMessageFlags(String type) {#to-ImapMessageFlags-java.lang.String-}
```
public static ImapMessageFlags to_ImapMessageFlags(String type)
```


执行从 long 到 [ImapMessageFlags](../../com.aspose.email/imapmessageflags) 的隐式转换。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| type | java.lang.String | 类型的值。 |

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags) - The result of the conversion.
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

