---
title: "EnumComparisonField"
second_title: "Aspose.Email for Java API 参考"
description: "表示枚举搜索字段。"
type: docs
weight: 181
url: /zh/java/com.aspose.email/enumcomparisonfield/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.QueryField](../../com.aspose.email/queryfield), [com.aspose.email.ComparisonField](../../com.aspose.email/comparisonfield)
```
public final class EnumComparisonField extends ComparisonField
```

表示枚举搜索字段。
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(int value)](#equals-int-) | 指示消息中的字段必须等于指定的值。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [in(Iterable<Integer> values)](#in-java.lang.Iterable-java.lang.Integer--) | 指示消息中的字段值必须在指定值列表中。 |
| [notEquals(int value)](#notEquals-int-) | 指示消息中的字段不得等于指定的值。 |
| [notIn(Iterable<Integer> values)](#notIn-java.lang.Iterable-java.lang.Integer--) | 指示消息中的字段值不得在指定值列表中。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [orderBy(boolean ascending)](#orderBy-boolean-) | 设置值，以指示客户端在字段上使用升序还是降序排序。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### equals(int value) {#equals-int-}
```
public final MailQuery equals(int value)
```


指示消息中的字段必须等于指定的值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int | 该值。 |

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query (one searching criterion).
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### in(Iterable<Integer> values) {#in-java.lang.Iterable-java.lang.Integer--}
```
public final MailQuery in(Iterable<Integer> values)
```


指示消息中的字段值必须在指定值列表中。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Iterable<java.lang.Integer> | 值 . |

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query (one searching criterion).
### notEquals(int value) {#notEquals-int-}
```
public final MailQuery notEquals(int value)
```


指示消息中的字段不得等于指定的值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int | 该值。 |

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query (one searching criterion).
### notIn(Iterable<Integer> values) {#notIn-java.lang.Iterable-java.lang.Integer--}
```
public final MailQuery notIn(Iterable<Integer> values)
```


指示消息中的字段值不得在指定值列表中。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Iterable<java.lang.Integer> | 值 . |

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query (one searching criterion).
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### orderBy(boolean ascending) {#orderBy-boolean-}
```
public final void orderBy(boolean ascending)
```


设置值，以指示客户端在字段上使用升序还是降序排序。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| ascending | boolean | 如果要使用升序排序，请设为 true，否则设为 false。 |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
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

