---
title: "ImapQueryBuilder"
second_title: "Aspose.Email for Java API 参考"
description: "表示 IMAP 协议使用的搜索表达式构建器。"
type: docs
weight: 343
url: /zh/java/com.aspose.email/imapquerybuilder/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.MailQueryBuilder](../../com.aspose.email/mailquerybuilder)
```
public final class ImapQueryBuilder extends MailQueryBuilder
```

表示 IMAP 协议使用的搜索表达式构建器。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [ImapQueryBuilder(Charset defaultEncoding)](#ImapQueryBuilder-java.nio.charset.Charset-) | 初始化一个新的 [ImapQueryBuilder](../../com.aspose.email/imapquerybuilder) 类的实例。 |
| [ImapQueryBuilder()](#ImapQueryBuilder--) | 初始化一个新的 [ImapQueryBuilder](../../com.aspose.email/imapquerybuilder) 类的实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [customSearch(String fieldValue)](#customSearch-java.lang.String-) | 根据扩展的服务器搜索语法搜索邮件。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBcc()](#getBcc--) | 获取允许在信封结构的 BCC 字段中查找包含指定字符串的消息的字段。 |
| [getBody()](#getBody--) | 获取允许在消息正文中查找包含指定字符串的消息的字段。 |
| [getCc()](#getCc--) | 获取允许在信封结构的 CC 字段中查找包含指定字符串的消息的字段。 |
| [getClass()](#getClass--) |  |
| [getDefaultEncoding()](#getDefaultEncoding--) | 获取查询构建器的默认编码（字符集） |
| [getESearchParameters()](#getESearchParameters--) | 获取或设置 ESEARCH 参数。此方法仅在服务器支持 ESEARCH 扩展时有效。 |
| [getFrom()](#getFrom--) | 获取允许在信封结构的 FROM 字段中查找包含指定字符串的消息的字段。 |
| [getInternalDate()](#getInternalDate--) | 获取允许按内部日期查找消息的字段。 |
| [getMessageSize()](#getMessageSize--) | 获取具有指定大小的邮件。 |
| [getModSeq()](#getModSeq--) | 修改序列 |
| [getQuery()](#getQuery--) | 获取查询。 |
| [getSentDate()](#getSentDate--) | 获取允许按发送日期查找消息的字段。 |
| [getSubject()](#getSubject--) | 获取允许在信封结构的 SUBJECT 字段中查找包含指定字符串的消息的字段。 |
| [getText()](#getText--) | 获取允许在标题（subject、from、to、cc）和消息正文中查找包含指定字符串的消息的字段。 |
| [getTo()](#getTo--) | 获取允许在信封结构的 TO 字段中查找包含指定字符串的消息的字段。 |
| [getUniqueId()](#getUniqueId--) | 唯一标识符 |
| [hasFlags(ImapMessageFlags flags)](#hasFlags-com.aspose.email.ImapMessageFlags-) | 搜索具有指定标志的邮件。 |
| [hasHeader(String fieldName, String fieldValue)](#hasHeader-java.lang.String-java.lang.String-) | 搜索具有指定字段名的标题且标题文本（冒号后面的内容）中包含指定字符串的邮件。 |
| [hasNoFlags(ImapMessageFlags flags)](#hasNoFlags-com.aspose.email.ImapMessageFlags-) | 搜索具有未指定标志的邮件。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [or(MailQuery query1, MailQuery query2)](#or-com.aspose.email.MailQuery-com.aspose.email.MailQuery-) | 搜索匹配任一搜索键的邮件。 |
| [setESearchParameters(ESearchOptions value)](#setESearchParameters-com.aspose.email.ESearchOptions-) | 获取或设置 ESEARCH 参数。此方法仅在服务器支持 ESEARCH 扩展时有效。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ImapQueryBuilder(Charset defaultEncoding) {#ImapQueryBuilder-java.nio.charset.Charset-}
```
public ImapQueryBuilder(Charset defaultEncoding)
```


初始化一个新的 [ImapQueryBuilder](../../com.aspose.email/imapquerybuilder) 类的实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| defaultEncoding | java.nio.charset.Charset | 包含查询构建器的默认编码（字符集）。 |

### ImapQueryBuilder() {#ImapQueryBuilder--}
```
public ImapQueryBuilder()
```


初始化一个新的 [ImapQueryBuilder](../../com.aspose.email/imapquerybuilder) 类的实例。

### customSearch(String fieldValue) {#customSearch-java.lang.String-}
```
public final MailQuery customSearch(String fieldValue)
```


根据扩展的服务器搜索语法搜索邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fieldValue | java.lang.String | 字段值。 |

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query (one searching criteria).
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
### getDefaultEncoding() {#getDefaultEncoding--}
```
public final Charset getDefaultEncoding()
```


获取查询构建器的默认编码（字符集）

**Returns:**
java.nio.charset.Charset
### getESearchParameters() {#getESearchParameters--}
```
public final ESearchOptions getESearchParameters()
```


获取或设置 ESEARCH 参数。此方法仅在服务器支持 ESEARCH 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:**
[ESearchOptions](../../com.aspose.email/esearchoptions)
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
### getMessageSize() {#getMessageSize--}
```
public final IntComparisonField getMessageSize()
```


获取具有指定大小的邮件。

值：表示邮件大小的 [IntComparisonField](../../com.aspose.email/intcomparisonfield)。

**Returns:**
[IntComparisonField](../../com.aspose.email/intcomparisonfield)
### getModSeq() {#getModSeq--}
```
public final ModificationSequenceField getModSeq()
```


修改序列

**Returns:**
[ModificationSequenceField](../../com.aspose.email/modificationsequencefield)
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
### getUniqueId() {#getUniqueId--}
```
public final SequenceSetField getUniqueId()
```


唯一标识符

**Returns:**
[SequenceSetField](../../com.aspose.email/sequencesetfield)
### hasFlags(ImapMessageFlags flags) {#hasFlags-com.aspose.email.ImapMessageFlags-}
```
public final MailQuery hasFlags(ImapMessageFlags flags)
```


搜索具有指定标志的邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| flags | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | 标志。 |

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query (one searching criteria).
### hasHeader(String fieldName, String fieldValue) {#hasHeader-java.lang.String-java.lang.String-}
```
public final MailQuery hasHeader(String fieldName, String fieldValue)
```


搜索具有指定字段名的标题且标题文本（冒号后面的内容）中包含指定字符串的邮件。如果搜索字符串为空长度，则匹配所有具有指定字段名的标题行的邮件，无论其内容如何。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fieldName | java.lang.String | 字段名称。 |
| fieldValue | java.lang.String | 字段值。 |

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query (one searching criteria).
### hasNoFlags(ImapMessageFlags flags) {#hasNoFlags-com.aspose.email.ImapMessageFlags-}
```
public final MailQuery hasNoFlags(ImapMessageFlags flags)
```


搜索具有未指定标志的邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| flags | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | 标志。 |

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
### setESearchParameters(ESearchOptions value) {#setESearchParameters-com.aspose.email.ESearchOptions-}
```
public final void setESearchParameters(ESearchOptions value)
```


获取或设置 ESEARCH 参数。此方法仅在服务器支持 ESEARCH 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [ESearchOptions](../../com.aspose.email/esearchoptions) |  |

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

