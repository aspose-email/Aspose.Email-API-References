---
title: "ModificationSequenceField"
second_title: "Aspose.Email for Java API 参考"
description: "定义用于搜索所选字段的值集合。"
type: docs
weight: 548
url: /zh/java/com.aspose.email/modificationsequencefield/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.QueryField](../../com.aspose.email/queryfield)
```
public class ModificationSequenceField extends QueryField
```

定义用于搜索所选字段的值集合。
## 方法

| 方法 | 描述 |
| --- | --- |
| [createQuery()](#createQuery--) | 创建搜索键。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getModificationSequence()](#getModificationSequence--) | 获取用于搜索的值 |
| [greaterOrEqualTo(long modificationSequence)](#greaterOrEqualTo-long-) | 设置一个值，以搜索修改序列大于或等于该值的消息。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) | 返回表示对象实例的字符串。 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getModificationSequence() {#getModificationSequence--}
```
public final long getModificationSequence()
```


获取用于搜索的值

**Returns:**
long
### greaterOrEqualTo(long modificationSequence) {#greaterOrEqualTo-long-}
```
public final void greaterOrEqualTo(long modificationSequence)
```


设置一个值，以搜索修改序列大于或等于该值的消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| modificationSequence | long | 要搜索的值 |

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

