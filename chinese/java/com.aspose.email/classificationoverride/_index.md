---
title: "ClassificationOverride"
second_title: "Aspose.Email for Java API 参考"
description: "表示用户对特定发件人收到的邮件应始终被分类的覆盖设置。"
type: docs
weight: 106
url: /zh/java/com.aspose.email/classificationoverride/
---

**Inheritance:**
java.lang.Object
```
public class ClassificationOverride
```

表示用户对特定发件人收到的邮件应始终如何分类的覆盖设置。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [ClassificationOverride()](#ClassificationOverride--) | 初始化类 [ClassificationOverride](../../com.aspose.email/classificationoverride) 的静态成员。 |
| [ClassificationOverride(MailAddress sender, int classifyAs)](#ClassificationOverride-com.aspose.email.MailAddress-int-) | 初始化类 [ClassificationOverride](../../com.aspose.email/classificationoverride) 的静态成员。 |
| [ClassificationOverride(String id, MailAddress sender, int classifyAs)](#ClassificationOverride-java.lang.String-com.aspose.email.MailAddress-int-) | 初始化类 [ClassificationOverride](../../com.aspose.email/classificationoverride) 的静态成员。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getClassifyAs()](#getClassifyAs--) | 获取或设置指定特定发件人收到的邮件应始终被分类方式的值。 |
| [getId()](#getId--) | 获取或设置覆盖的唯一标识符。 |
| [getSender()](#getSender--) | 获取或设置为其创建覆盖的发件人的电子邮件地址信息。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setClassifyAs(int value)](#setClassifyAs-int-) | 获取或设置指定特定发件人收到的邮件应始终被分类方式的值。 |
| [setId(String value)](#setId-java.lang.String-) | 获取或设置覆盖的唯一标识符。 |
| [setSender(MailAddress value)](#setSender-com.aspose.email.MailAddress-) | 获取或设置为其创建覆盖的发件人的电子邮件地址信息。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ClassificationOverride() {#ClassificationOverride--}
```
public ClassificationOverride()
```


初始化类 [ClassificationOverride](../../com.aspose.email/classificationoverride) 的静态成员。

### ClassificationOverride(MailAddress sender, int classifyAs) {#ClassificationOverride-com.aspose.email.MailAddress-int-}
```
public ClassificationOverride(MailAddress sender, int classifyAs)
```


初始化类 [ClassificationOverride](../../com.aspose.email/classificationoverride) 的静态成员。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sender | [MailAddress](../../com.aspose.email/mailaddress) | 为其创建覆盖规则的发件人的电子邮件地址信息。 |
| classifyAs | int | 指定特定发件人收到的邮件应始终被分类为何种方式的值。 |

### ClassificationOverride(String id, MailAddress sender, int classifyAs) {#ClassificationOverride-java.lang.String-com.aspose.email.MailAddress-int-}
```
public ClassificationOverride(String id, MailAddress sender, int classifyAs)
```


初始化类 [ClassificationOverride](../../com.aspose.email/classificationoverride) 的静态成员。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | 覆盖的唯一标识符。 |
| sender | [MailAddress](../../com.aspose.email/mailaddress) | 为其创建覆盖规则的发件人的电子邮件地址信息。 |
| classifyAs | int | 指定特定发件人收到的邮件应始终被分类为何种方式的值。 |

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
### getClassifyAs() {#getClassifyAs--}
```
public final int getClassifyAs()
```


获取或设置指定特定发件人收到的邮件应始终被分类方式的值。

**Returns:**
int
### getId() {#getId--}
```
public final String getId()
```


获取或设置覆盖的唯一标识符。

**Returns:**
java.lang.String
### getSender() {#getSender--}
```
public final MailAddress getSender()
```


获取或设置为其创建覆盖的发件人的电子邮件地址信息。

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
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




### setClassifyAs(int value) {#setClassifyAs-int-}
```
public final void setClassifyAs(int value)
```


获取或设置指定特定发件人收到的邮件应始终被分类方式的值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setId(String value) {#setId-java.lang.String-}
```
public final void setId(String value)
```


获取或设置覆盖的唯一标识符。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setSender(MailAddress value) {#setSender-com.aspose.email.MailAddress-}
```
public final void setSender(MailAddress value)
```


获取或设置为其创建覆盖的发件人的电子邮件地址信息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MailAddress](../../com.aspose.email/mailaddress) |  |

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

