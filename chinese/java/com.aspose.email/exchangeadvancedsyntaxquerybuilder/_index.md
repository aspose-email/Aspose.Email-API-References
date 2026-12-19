---
title: "ExchangeAdvancedSyntaxQueryBuilder"
second_title: "Aspose.Email for Java API 参考"
description: "表示基于 Exchange 协议使用的高级查询语法（AQS）构建搜索表达式的构建器。"
type: docs
weight: 188
url: /zh/java/com.aspose.email/exchangeadvancedsyntaxquerybuilder/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.MailQueryBuilder](../../com.aspose.email/mailquerybuilder)
```
public final class ExchangeAdvancedSyntaxQueryBuilder extends MailQueryBuilder
```

表示基于 Exchange 协议使用的高级查询语法（AQS）构建搜索表达式的构建器。AQS 是用于表达搜索条件的搜索过滤器的替代方案。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [ExchangeAdvancedSyntaxQueryBuilder()](#ExchangeAdvancedSyntaxQueryBuilder--) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAttachment()](#getAttachment--) | 获取允许通过指定附件名称查找项目的字段。 |
| [getBcc()](#getBcc--) | 获取允许在信封结构的 BCC 字段中查找包含指定字符串的消息的字段。 |
| [getBody()](#getBody--) | 获取允许在消息正文中查找包含指定字符串的消息的字段。 |
| [getCategory()](#getCategory--) |  |
| [getCc()](#getCc--) | 获取允许在信封结构的 CC 字段中查找包含指定字符串的消息的字段。 |
| [getClass()](#getClass--) |  |
| [getDefaultEncoding()](#getDefaultEncoding--) | 获取查询构建器的默认编码（字符集） |
| [getFrom()](#getFrom--) | 获取允许在信封结构的 FROM 字段中查找包含指定字符串的消息的字段。 |
| [getImportance()](#getImportance--) |  |
| [getInternalDate()](#getInternalDate--) | 获取允许按内部日期查找消息的字段。 |
| [getIsflagged()](#getIsflagged--) |  |
| [getKind()](#getKind--) |  |
| [getParticipants()](#getParticipants--) |  |
| [getQuery()](#getQuery--) | 获取查询。 |
| [getSentDate()](#getSentDate--) | 获取允许按发送日期查找消息的字段。 |
| [getSize()](#getSize--) |  |
| [getSubject()](#getSubject--) | 获取允许在信封结构的 SUBJECT 字段中查找包含指定字符串的消息的字段。 |
| [getText()](#getText--) | 获取允许在标题（subject、from、to、cc）和消息正文中查找包含指定字符串的消息的字段。 |
| [getTo()](#getTo--) | 获取允许在信封结构的 TO 字段中查找包含指定字符串的消息的字段。 |
| [hasAttachment()](#hasAttachment--) |  |
| [hashCode()](#hashCode--) |  |
| [isRead()](#isRead--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [or(MailQuery query1, MailQuery query2)](#or-com.aspose.email.MailQuery-com.aspose.email.MailQuery-) | 搜索匹配任一搜索键的邮件。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ExchangeAdvancedSyntaxQueryBuilder() {#ExchangeAdvancedSyntaxQueryBuilder--}
```
public ExchangeAdvancedSyntaxQueryBuilder()
```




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
### getAttachment() {#getAttachment--}
```
public final StringComparisonField getAttachment()
```


获取允许通过指定附件名称查找项目的字段。

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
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
### getCategory() {#getCategory--}
```
public final StringComparisonField getCategory()
```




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
### getDefaultEncoding() {#getDefaultEncoding--}
```
public final Charset getDefaultEncoding()
```


获取查询构建器的默认编码（字符集）

**Returns:**
java.nio.charset.Charset
### getFrom() {#getFrom--}
```
public final StringComparisonField getFrom()
```


获取允许在信封结构的 FROM 字段中查找包含指定字符串的消息的字段。

值：表示发件人搜索字段的 [DateComparisonField](../../com.aspose.email/datecomparisonfield)。

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getImportance() {#getImportance--}
```
public final StringComparisonField getImportance()
```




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
### getIsflagged() {#getIsflagged--}
```
public final BoolComparisonField getIsflagged()
```




**Returns:**
[BoolComparisonField](../../com.aspose.email/boolcomparisonfield)
### getKind() {#getKind--}
```
public final EnumComparisonField getKind()
```




**Returns:**
[EnumComparisonField](../../com.aspose.email/enumcomparisonfield)
### getParticipants() {#getParticipants--}
```
public final StringComparisonField getParticipants()
```




**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getQuery() {#getQuery--}
```
public final MailQuery getQuery()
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
### getSize() {#getSize--}
```
public final IntComparisonField getSize()
```




**Returns:**
[IntComparisonField](../../com.aspose.email/intcomparisonfield)
### getSubject() {#getSubject--}
```
public final StringComparisonField getSubject()
```


获取允许在信封结构的 SUBJECT 字段中查找包含指定字符串的消息的字段。

值：表示主题搜索字段的 [DateComparisonField](../../com.aspose.email/datecomparisonfield)。

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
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
### hasAttachment() {#hasAttachment--}
```
public final BoolComparisonField hasAttachment()
```




**Returns:**
[BoolComparisonField](../../com.aspose.email/boolcomparisonfield)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isRead() {#isRead--}
```
public final BoolComparisonField isRead()
```




**Returns:**
[BoolComparisonField](../../com.aspose.email/boolcomparisonfield)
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
public final MailQuery or(MailQuery query1, MailQuery query2)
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

