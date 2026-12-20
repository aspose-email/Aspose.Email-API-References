---
title: "类 PersonalStorageQueryBuilder"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Storage.Pst.PersonalStorageQueryBuilder 类。构建针对 PST 消息和文件夹的搜索查询"
type: docs
weight: 19400
url: /zh/net/aspose.email.storage.pst/personalstoragequerybuilder/
---
## PersonalStorageQueryBuilder class

为 PST 的邮件和文件夹构建搜索查询。

```csharp
public sealed class PersonalStorageQueryBuilder : MailQueryBuilder
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [PersonalStorageQueryBuilder](personalstoragequerybuilder/)() | 初始化 `PersonalStorageQueryBuilder` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Bcc](../../aspose.email.tools.search/mailquerybuilder/bcc/) { get; } | 获取字段，以便在信封结构的 BCC 字段中查找包含指定字符串的消息。 |
| [Body](../../aspose.email.tools.search/mailquerybuilder/body/) { get; } | 获取字段，以便在消息正文中查找包含指定字符串的消息。 |
| [Cc](../../aspose.email.tools.search/mailquerybuilder/cc/) { get; } | 获取字段，以便在信封结构的 CC 字段中查找包含指定字符串的消息。 |
| [ContainerClass](../../aspose.email.storage.pst/personalstoragequerybuilder/containerclass/) { get; } | 获取用于按容器类搜索文件夹的字段。 |
| [ContentsCount](../../aspose.email.storage.pst/personalstoragequerybuilder/contentscount/) { get; } | 获取用于按包含项数量搜索文件夹的字段。 |
| [DefaultEncoding](../../aspose.email.tools.search/mailquerybuilder/defaultencoding/) { get; } | 获取查询构建器的默认编码（字符集）。 |
| [FolderName](../../aspose.email.storage.pst/personalstoragequerybuilder/foldername/) { get; } | 获取用于按名称搜索文件夹的字段。 |
| [From](../../aspose.email.tools.search/mailquerybuilder/from/) { get; } | 获取允许在信封结构的 FROM 字段中查找包含指定字符串的邮件的字段。 |
| [Importance](../../aspose.email.storage.pst/personalstoragequerybuilder/importance/) { get; } | 获取用于按重要性搜索邮件的字段。 |
| [InternalDate](../../aspose.email.tools.search/mailquerybuilder/internaldate/) { get; } | 获取允许按内部日期查找邮件的字段。 |
| [MessageClass](../../aspose.email.storage.pst/personalstoragequerybuilder/messageclass/) { get; } | 获取用于按邮件类搜索邮件的字段。 |
| [MessageId](../../aspose.email.storage.pst/personalstoragequerybuilder/messageid/) { get; } | 获取用于按 Message-ID 头部搜索邮件的字段。 |
| [MessageSize](../../aspose.email.storage.pst/personalstoragequerybuilder/messagesize/) { get; } | 获取用于按大小（字节）搜索邮件的字段。 |
| [OnlyFoldersCreatedByUser](../../aspose.email.storage.pst/personalstoragequerybuilder/onlyfolderscreatedbyuser/) { get; } | 获取仅搜索用户创建的文件夹、排除标准 Outlook 文件夹的字段。 |
| [SentDate](../../aspose.email.tools.search/mailquerybuilder/sentdate/) { get; } | 获取允许按发送日期查找邮件的字段。 |
| [Subject](../../aspose.email.tools.search/mailquerybuilder/subject/) { get; } | 获取允许在信封结构的 SUBJECT 字段中查找包含指定字符串的邮件的字段。 |
| [Text](../../aspose.email.tools.search/mailquerybuilder/text/) { get; } | 获取允许在邮件的标题（subject、from、to、cc）和正文中查找包含指定字符串的邮件的字段。 |
| [To](../../aspose.email.tools.search/mailquerybuilder/to/) { get; } | 获取允许在信封结构的 TO 字段中查找包含指定字符串的邮件的字段。 |
| [UnreadContentsCount](../../aspose.email.storage.pst/personalstoragequerybuilder/unreadcontentscount/) { get; } | 获取用于按未读项数量搜索文件夹的字段。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [FindConversationThread](../../aspose.email.storage.pst/personalstoragequerybuilder/findconversationthread/)(MessageInfo) | 添加一个条件，以查找与指定邮件属于同一会话的邮件。 |
| [GetQuery](../../aspose.email.tools.search/mailquerybuilder/getquery/)() | 获取查询。 |
| [HasFlags](../../aspose.email.storage.pst/personalstoragequerybuilder/hasflags/)(MapiMessageFlags) | 添加一个条件，以查找已设置指定标志的邮件。 |
| [HasNoFlags](../../aspose.email.storage.pst/personalstoragequerybuilder/hasnoflags/)(MapiMessageFlags) | 添加一个条件，以查找未设置指定标志的邮件。 |
| [HasNoSubfolders](../../aspose.email.storage.pst/personalstoragequerybuilder/hasnosubfolders/)() | 添加一个条件，以查找没有子文件夹的文件夹。 |
| [HasSubfolders](../../aspose.email.storage.pst/personalstoragequerybuilder/hassubfolders/)() | 添加一个条件，以查找包含子文件夹的文件夹。 |
| [Or](../../aspose.email.tools.search/mailquerybuilder/or/)(MailQuery, MailQuery) | 搜索匹配任一搜索键的邮件。提供两个表达式之间的析取（OR）。 |

## 备注

通过构建器的字段添加条件：对于邮件，使用从 `MailQueryBuilder` 继承的字段，如 `From` 或 `Subject`，以及 `MessageClass` 等字段；对于文件夹，使用 `FolderName`、`ContentsCount` 等。所有条件将被组合。将 `GetQuery` 的结果传递给 `FolderInfo.GetContents` 或 `FolderInfo.GetSubFolders`。

## 示例

此示例查找收件箱中来自特定发件人且主题包含 "invoice" 的未读邮件。

[C#]

```csharp
using (var pst = PersonalStorage.FromFile("archive.pst"))
{
    var inbox = pst.GetPredefinedFolder(StandardIpmFolder.Inbox);

    var builder = new PersonalStorageQueryBuilder();
    builder.From.Contains("billing@example.com");
    builder.Subject.Contains("invoice", true);
    builder.HasNoFlags(MapiMessageFlags.MSGFLAG_READ);

    foreach (var messageInfo in inbox.GetContents(builder.GetQuery()))
    {
        Console.WriteLine(messageInfo.Subject);
    }
}
```

[Visual Basic]

```csharp
Using pst As PersonalStorage = PersonalStorage.FromFile("archive.pst")
    Dim inbox As FolderInfo = pst.GetPredefinedFolder(StandardIpmFolder.Inbox)

    Dim builder As New PersonalStorageQueryBuilder()
    builder.From.Contains("billing@example.com")
    builder.Subject.Contains("invoice", True)
    builder.HasNoFlags(MapiMessageFlags.MSGFLAG_READ)

    For Each messageInfo As MessageInfo In inbox.GetContents(builder.GetQuery())
        Console.WriteLine(messageInfo.Subject)
    Next
End Using
```

### 另请参见

* class [MailQueryBuilder](../../aspose.email.tools.search/mailquerybuilder/)
* namespace [Aspose.Email.Storage.Pst](../../aspose.email.storage.pst/)
* assembly [Aspose.Email](../../)


