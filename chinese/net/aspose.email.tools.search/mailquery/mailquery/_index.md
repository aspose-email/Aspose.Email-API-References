---
title: "MailQuery.MailQuery"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MailQuery 构造函数。初始化 MailQuery 类的新实例"
type: docs
weight: 10
url: /zh/net/aspose.email.tools.search/mailquery/mailquery/
---
## MailQuery(string) {#constructor}

初始化 [`MailQuery`](../) 类的新实例。

```csharp
public MailQuery(string queryString)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| queryString | 字符串 | 查询字符串。 |

## 备注

查询字符串应具有以下形式。

简单表达式的示例：

'&lt;Field name&gt;' &lt;Comparison operator&gt; '&lt;Field value&gt;',

其中 &lt;Field Name&gt; - 用于过滤的消息字段名称，&lt;Comparison operator&gt; - 比较运算符，顾名思义，用于比较消息字段和指定值，&lt;Field value&gt; - 与消息字段比较的值。

多个简单表达式可以组合成复合表达式，例如：(&lt;Simple expression 1&gt; &amp; &lt;Simple expression 2&gt;) &#x7C; &lt;Simple expression 3&gt;，

其中 "&amp;" - 逻辑与（AND）运算符，"&#x7C;" - 逻辑或（OR）运算符

目前允许以下值作为字段名称（&lt;Field name&gt;）：

"To" - 表示消息的收件人（TO）字段，"Text" - 表示消息头部或正文中的字符串，"Bcc" - 表示消息的密件抄送（BCC）字段，"Body" - 表示消息正文中的字符串，"Cc" - 表示消息的抄送（CC）字段，"From" - 表示消息的发件人（From）字段，"Subject" - 表示消息主题中的字符串，"InternalDate" - 表示消息的内部日期，"SentDate" - 表示消息的发送日期

此外，IMAP 协议允许以下字段名称：

"Answered" - 表示消息的 /Answered 标志，"Seen" - 表示消息的 /Seen 标志，"Flagged" - 表示消息的 /Flagged 标志，"Draft" - 表示消息的 /Draft 标志，"Deleted" - 表示消息的 /Deleted 标志，"Recent" - 表示消息的 /Recent 标志，"MessageSize" - 表示消息的大小（字节）

此外，以下字段名称在 Exchange 中是允许的：

\"IsRead\" - 指示消息是否已被读取 \"HasAttachment\" - 指示消息是否有附件 \"IsSubmitted\" - 指示消息是否已提交到发件箱 \"ContentClass\" - 表示项目的内容类

此外，以下字段名称在 pst/ost 文件中是允许的：

\"MessageClass\" - 表示消息类 \"ContainerClass\" - 表示文件夹容器类 \"Importance\" - 表示消息的重要性 \"MessageSize\" - 表示消息的大小（字节） \"FolderName\" - 表示文件夹名称 \"ContentsCount\" - 表示文件夹中项目的总数 \"UnreadContentsCount\" - 表示文件夹中未读项目的数量。 \"Subfolders\" - 指示文件夹是否有子文件夹 \"Read\" - 消息标记为已读取 \"HasAttachment\" - 消息至少有一个附件 \"Unsent\" - 消息仍在撰写中 \"Unmodified\" - 消息自首次保存（如果未发送）或发送后送达后未被修改 \"FromMe\" - 接收消息的用户也是发送该消息的用户 \"Resend\" - 消息包含请求重新发送的操作并附有未送达报告 \"NotifyRead\" - 发送者请求在收件人首次阅读时收到通知 \"NotifyUnread\" - 发送者请求在收件人在阅读前删除或消息对象过期时收到通知 \"EverRead\" - 消息至少被读取过一次

字段值 (&lt;Field value&gt;) 可以取以下值：文本字段 - 任意字符串，日期类型字段 - \"d-MMM-yyy\" 格式的字符串，例如 \"10-Feb-2009\"，布尔标志字段 - \"True\" 或 \"False\"

## 示例

```csharp
MailQuery mailQuery = new MailQuery("(('From' Contains 'test@test.com' | 'Seen' = 'True') & 'SentDate' >= '12-May-2010')");
```

### 另请参见

* class [MailQuery](../)
* namespace [Aspose.Email.Tools.Search](../../mailquery/)
* assembly [Aspose.Email](../../../)

---

## MailQuery(string, string) {#constructor_1}

初始化 [`MailQuery`](../) 类的新实例。

```csharp
public MailQuery(string queryString, string orderByString)
```

## 备注

排序查询字符串应具有以下视图。

简单表达式的示例：

'&lt;Field name&gt;' OrderBy ['ASC'&#x7C;'DESC'],

其中 &lt;Field Name&gt; - 用于排序的消息字段名称，['ASC'&#x7C;'DESC'] - 排序操作符，允许升序或降序排序，

多个简单表达式可以组合成复合表达式，例如：(&lt;Simple expression 1&gt; &amp; &lt;Simple expression 2&gt;)，

## 示例

```csharp
MailQuery mailQuery = new MailQuery("", "(('From' OrderBy 'ASC') & ('SentDate' OrderBy 'DESC'))");
```

### 另请参见

* class [MailQuery](../)
* namespace [Aspose.Email.Tools.Search](../../mailquery/)
* assembly [Aspose.Email](../../../)


