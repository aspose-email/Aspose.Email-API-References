---
title: "SequenceSetField"
second_title: "Aspose.Email for Java API 参考"
description: "定义用于搜索所选字段的值集合。"
type: docs
weight: 665
url: /zh/java/com.aspose.email/sequencesetfield/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.QueryField](../../com.aspose.email/queryfield)
```
public class SequenceSetField extends QueryField
```

定义用于搜索所选字段的值集合。
## 方法

| 方法 | 描述 |
| --- | --- |
| [add(SequenceSetBaseValue value)](#add-com.aspose.email.SequenceSetBaseValue-) | 向搜索添加值。 |
| [createQuery()](#createQuery--) | 创建搜索键。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getValues()](#getValues--) | 获取用于搜索的值 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) | 返回表示对象实例的字符串。 |
| [to_MailQuery(SequenceSetField seqSetField)](#to-MailQuery-com.aspose.email.SequenceSetField-) | 创建搜索键。 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### add(SequenceSetBaseValue value) {#add-com.aspose.email.SequenceSetBaseValue-}
```
public final void add(SequenceSetBaseValue value)
```


向搜索添加值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [SequenceSetBaseValue](../../com.aspose.email/sequencesetbasevalue) | 要搜索的值 |

### createQuery() {#createQuery--}
```
public final MailQuery createQuery()
```


创建搜索键。

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query.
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
### getValues() {#getValues--}
```
public final SequenceSetBaseValue[] getValues()
```


获取用于搜索的值

**Returns:**
com.aspose.email.SequenceSetBaseValue[]
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### toString() {#toString--}
```
public String toString()
```


返回表示对象实例的字符串。

**Returns:**
java.lang.String - 返回表示对象实例的字符串。
### to_MailQuery(SequenceSetField seqSetField) {#to-MailQuery-com.aspose.email.SequenceSetField-}
```
public static MailQuery to_MailQuery(SequenceSetField seqSetField)
```


创建搜索键。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| seqSetField | [SequenceSetField](../../com.aspose.email/sequencesetfield) | SequenceSet 对象实例 |

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query.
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

