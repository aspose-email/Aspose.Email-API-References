---
title: "ExchangeQueryBuilder"
second_title: "Aspose.Email for Java API 参考"
description: "表示基于 Exchange 协议使用的搜索过滤器的搜索表达式构建器。"
type: docs
weight: 227
url: /zh/java/com.aspose.email/exchangequerybuilder/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.MailQueryBuilder](../../com.aspose.email/mailquerybuilder)
```
public final class ExchangeQueryBuilder extends MailQueryBuilder
```

表示基于 Exchange 协议使用的搜索过滤器的搜索表达式构建器。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [ExchangeQueryBuilder()](#ExchangeQueryBuilder--) | 初始化 [ExchangeQueryBuilder](../../com.aspose.email/exchangequerybuilder) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAppointment()](#getAppointment--) | 获取用于创建查询的约会属性对象 |
| [getBcc()](#getBcc--) | 获取允许在信封结构的 BCC 字段中查找包含指定字符串的消息的字段。 |
| [getBody()](#getBody--) | 获取允许在消息正文中查找包含指定字符串的消息的字段。 |
| [getCc()](#getCc--) | 获取允许在信封结构的 CC 字段中查找包含指定字符串的消息的字段。 |
| [getClass()](#getClass--) |  |
| [getContact()](#getContact--) | 获取具有联系人属性的对象以创建查询 |
| [getContentClass()](#getContentClass--) | 获取具有指定内容类的项。 |
| [getDefaultEncoding()](#getDefaultEncoding--) | 获取查询构建器的默认编码（字符集） |
| [getExtendedProperties()](#getExtendedProperties--) |  |
| [getFrom()](#getFrom--) | 获取允许在信封结构的 FROM 字段中查找包含指定字符串的消息的字段。 |
| [getInternalDate()](#getInternalDate--) | 获取允许按内部日期查找消息的字段。 |
| [getItemSize()](#getItemSize--) | 获取用于查找具有指定大小的项的字段。 |
| [getMessageId()](#getMessageId--) | 获取允许在信封结构的 MessageId 字段中查找包含指定字符串的邮件的字段。 |
| [getQuery()](#getQuery--) | 获取查询。 |
| [getSentDate()](#getSentDate--) | 获取允许按发送日期查找消息的字段。 |
| [getSubject()](#getSubject--) | 获取允许在信封结构的 SUBJECT 字段中查找包含指定字符串的消息的字段。 |
| [getTaskStatus()](#getTaskStatus--) | 获取用于查找包含指定状态的任务的字段。 |
| [getText()](#getText--) | 获取允许在标题（subject、from、to、cc）和消息正文中查找包含指定字符串的消息的字段。 |
| [getTo()](#getTo--) | 获取允许在信封结构的 TO 字段中查找包含指定字符串的消息的字段。 |
| [hasFlags(int flags)](#hasFlags-int-) | 搜索具有指定标志的邮件。 |
| [hasNoFlags(int flags)](#hasNoFlags-int-) | 搜索具有未指定标志的邮件。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [or(MailQuery query1, MailQuery query2)](#or-com.aspose.email.MailQuery-com.aspose.email.MailQuery-) | 搜索匹配任一搜索键的邮件。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ExchangeQueryBuilder() {#ExchangeQueryBuilder--}
```
public ExchangeQueryBuilder()
```


初始化 [ExchangeQueryBuilder](../../com.aspose.email/exchangequerybuilder) 类的新实例。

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
### getAppointment() {#getAppointment--}
```
public final AppointmentQueryBuilder getAppointment()
```


获取用于创建查询的约会属性对象

**Returns:**
[AppointmentQueryBuilder](../../com.aspose.email/appointmentquerybuilder)
### getBcc() {#getBcc--}
```
public final StringComparisonField getBcc()
```


获取允许在信封结构的 BCC 字段中查找包含指定字符串的消息的字段。

值：表示 BCC 搜索字段的 [DateComparisonField](../../com.aspose.email/datecomparisonfield)。

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getBody() {#getBody--}
```
public final StringComparisonField getBody()
```


获取允许在消息正文中查找包含指定字符串的消息的字段。

值：表示正文搜索字段的 [DateComparisonField](../../com.aspose.email/datecomparisonfield)。

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getCc() {#getCc--}
```
public final StringComparisonField getCc()
```


获取允许在信封结构的 CC 字段中查找包含指定字符串的消息的字段。

值：表示抄送搜索字段的 [DateComparisonField](../../com.aspose.email/datecomparisonfield)。

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getContact() {#getContact--}
```
public final ContactQueryBuilder getContact()
```


获取具有联系人属性的对象以创建查询

**Returns:**
[ContactQueryBuilder](../../com.aspose.email/contactquerybuilder)
### getContentClass() {#getContentClass--}
```
public final StringComparisonField getContentClass()
```


获取具有指定内容类的项。

值：表示内容类的 [StringComparisonField](../../com.aspose.email/stringcomparisonfield)。

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getDefaultEncoding() {#getDefaultEncoding--}
```
public final Charset getDefaultEncoding()
```


获取查询构建器的默认编码（字符集）

**Returns:**
java.nio.charset.Charset
### getExtendedProperties() {#getExtendedProperties--}
```
public final ExtendedPropertiesComparisonField getExtendedProperties()
```


值：获取包含属性描述符和比较字段对的字典，以通过扩展属性进行搜索。

**Returns:**
[ExtendedPropertiesComparisonField](../../com.aspose.email/extendedpropertiescomparisonfield)
### getFrom() {#getFrom--}
```
public final StringComparisonField getFrom()
```


获取允许在信封结构的 FROM 字段中查找包含指定字符串的消息的字段。

值：表示发件人搜索字段的 [DateComparisonField](../../com.aspose.email/datecomparisonfield)。

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getInternalDate() {#getInternalDate--}
```
public final DateComparisonField getInternalDate()
```


获取允许按内部日期查找消息的字段。

值：表示内部日期搜索字段的 [DateComparisonField](../../com.aspose.email/datecomparisonfield)。

**Returns:**
[DateComparisonField](../../com.aspose.email/datecomparisonfield)
### getItemSize() {#getItemSize--}
```
public final IntComparisonField getItemSize()
```


获取用于查找具有指定大小的项的字段。

**Returns:**
[IntComparisonField](../../com.aspose.email/intcomparisonfield)
### getMessageId() {#getMessageId--}
```
public final StringComparisonField getMessageId()
```


获取允许在信封结构的 MessageId 字段中查找包含指定字符串的邮件的字段。

值：表示 MessageId 搜索字段的 [DateComparisonField](../../com.aspose.email/datecomparisonfield)。

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getQuery() {#getQuery--}
```
public MailQuery getQuery()
```


获取查询。

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query.
### getSentDate() {#getSentDate--}
```
public final DateComparisonField getSentDate()
```


获取允许按发送日期查找消息的字段。

值：表示发送日期搜索字段的 [DateComparisonField](../../com.aspose.email/datecomparisonfield)。

**Returns:**
[DateComparisonField](../../com.aspose.email/datecomparisonfield)
### getSubject() {#getSubject--}
```
public final StringComparisonField getSubject()
```


获取允许在信封结构的 SUBJECT 字段中查找包含指定字符串的消息的字段。

值：表示主题搜索字段的 [DateComparisonField](../../com.aspose.email/datecomparisonfield)。

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getTaskStatus() {#getTaskStatus--}
```
public final EnumComparisonField getTaskStatus()
```


获取用于查找包含指定状态的任务的字段。服务器兼容性：Exchange 2010 及更高版本

**Returns:**
[EnumComparisonField](../../com.aspose.email/enumcomparisonfield)
### getText() {#getText--}
```
public final StringComparisonField getText()
```


获取允许在标题（subject、from、to、cc）和消息正文中查找包含指定字符串的消息的字段。

值：表示文本标题或正文搜索字段的 [DateComparisonField](../../com.aspose.email/datecomparisonfield)。

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getTo() {#getTo--}
```
public final StringComparisonField getTo()
```


获取允许在信封结构的 TO 字段中查找包含指定字符串的消息的字段。

值：表示收件人搜索字段的 [DateComparisonField](../../com.aspose.email/datecomparisonfield)。

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### hasFlags(int flags) {#hasFlags-int-}
```
public final MailQuery hasFlags(int flags)
```


搜索具有指定标志的邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 标志 | int | 标志。 |

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query (one searching criteria).
### hasNoFlags(int flags) {#hasNoFlags-int-}
```
public final MailQuery hasNoFlags(int flags)
```


搜索具有未指定标志的邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 标志 | int | 标志。 |

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query (one searching criteria).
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




### or(MailQuery query1, MailQuery query2) {#or-com.aspose.email.MailQuery-com.aspose.email.MailQuery-}
```
public MailQuery or(MailQuery query1, MailQuery query2)
```


搜索匹配任一搜索键的邮件。提供两个表达式之间的析取（OR）。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query1 | [MailQuery](../../com.aspose.email/mailquery) | 查询1。 |
| query2 | [MailQuery](../../com.aspose.email/mailquery) | 查询2。 |

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query (one searching criterion).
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

