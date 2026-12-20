---
title: "类 JmapClient"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Jmap.JmapClient 类。使用 Aspose.Email 消息和元数据访问 JMAP 邮件。"
type: docs
weight: 15580
url: /zh/net/aspose.email.clients.jmap/jmapclient/
---
## JmapClient class

使用 Aspose.Email 消息和元数据访问 JMAP 邮件。

```csharp
public sealed class JmapClient : IDisposable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [JmapClient](jmapclient/)(JmapClientOptions) | 初始化客户端。捕获设置；注入的传输保持调用方拥有。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [AccessToken](../../aspose.email.clients.jmap/jmapclient/accesstoken/) { get; set; } | 获取或设置用于后续请求的承载令牌。 |
| [AccountId](../../aspose.email.clients.jmap/jmapclient/accountid/) { get; } | 连接后获取选定的邮件账户。 |
| [Session](../../aspose.email.clients.jmap/jmapclient/session/) { get; } | 获取已发现的会话，或在连接前为 null。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [AddMessageToFolder](../../aspose.email.clients.jmap/jmapclient/addmessagetofolder/)(string, string, CancellationToken) | 将消息添加到文件夹中，同时不移除其其他成员关系。 |
| [AddMessageToFolderAsync](../../aspose.email.clients.jmap/jmapclient/addmessagetofolderasync/)(string, string, CancellationToken) | 在工作线程上运行 AddMessageToFolder，并支持 HTTP I/O 的取消。 |
| [AppendMessage](../../aspose.email.clients.jmap/jmapclient/appendmessage/)(string, MailMessage, CancellationToken) | 将 MailMessage 导入到文件夹并返回 JMAP 邮件 ID。 |
| [AppendMessageAsync](../../aspose.email.clients.jmap/jmapclient/appendmessageasync/)(string, MailMessage, CancellationToken) | 在工作线程上运行 AppendMessage，并支持 HTTP I/O 的取消。 |
| [Connect](../../aspose.email.clients.jmap/jmapclient/connect/)(CancellationToken) | 发现会话并选择邮件账户。 |
| [ConnectAsync](../../aspose.email.clients.jmap/jmapclient/connectasync/)(CancellationToken) | 在工作线程上运行 Connect，并支持 HTTP I/O 的取消。 |
| [CreateFolder](../../aspose.email.clients.jmap/jmapclient/createfolder/)(string, string, CancellationToken) | 创建文件夹并返回服务器分配的元数据。 |
| [CreateFolderAsync](../../aspose.email.clients.jmap/jmapclient/createfolderasync/)(string, string, CancellationToken) | 在工作线程上运行 CreateFolder，并支持 HTTP I/O 的取消。 |
| [DeleteFolder](../../aspose.email.clients.jmap/jmapclient/deletefolder/)(string, CancellationToken) | 删除空文件夹。消息永不被隐式销毁。 |
| [DeleteFolderAsync](../../aspose.email.clients.jmap/jmapclient/deletefolderasync/)(string, CancellationToken) | 在工作线程上运行 DeleteFolder，并支持 HTTP I/O 的取消。 |
| [DeleteMessage](../../aspose.email.clients.jmap/jmapclient/deletemessage/)(string, CancellationToken) | 在所有文件夹中永久销毁消息。此操作无法撤销。 |
| [DeleteMessageAsync](../../aspose.email.clients.jmap/jmapclient/deletemessageasync/)(string, CancellationToken) | 在工作线程上运行 DeleteMessage，并支持 HTTP I/O 的取消。 |
| [Dispose](../../aspose.email.clients.jmap/jmapclient/dispose/)() | 释放此客户端。注入的传输不会被释放。 |
| [FetchMessage](../../aspose.email.clients.jmap/jmapclient/fetchmessage/)(string, CancellationToken) | 下载完整的 MIME 消息，包括附件。 |
| [FetchMessageAsync](../../aspose.email.clients.jmap/jmapclient/fetchmessageasync/)(string, CancellationToken) | 在工作线程上运行 FetchMessage，并支持 HTTP I/O 的取消。 |
| [ListFolders](../../aspose.email.clients.jmap/jmapclient/listfolders/)(CancellationToken) | 列出所选账户中的邮件文件夹。 |
| [ListFoldersAsync](../../aspose.email.clients.jmap/jmapclient/listfoldersasync/)(CancellationToken) | 在工作线程上运行 ListFolders，并支持 HTTP I/O 的取消。 |
| [ListIdentities](../../aspose.email.clients.jmap/jmapclient/listidentities/)(CancellationToken) | 列出所选账户的发送身份。 |
| [ListIdentitiesAsync](../../aspose.email.clients.jmap/jmapclient/listidentitiesasync/)(CancellationToken) | 在工作线程上运行 ListIdentities，并支持 HTTP I/O 的取消。 |
| [ListMessages](../../aspose.email.clients.jmap/jmapclient/listmessages/)(string, MailQuery, int, int, CancellationToken) | 列出一页消息元数据，可选使用 MailQuery 进行过滤。 |
| [ListMessagesAsync](../../aspose.email.clients.jmap/jmapclient/listmessagesasync/)(string, MailQuery, int, int, CancellationToken) | 在工作线程上运行 ListMessages，并支持 HTTP I/O 的取消。 |
| [MoveMessage](../../aspose.email.clients.jmap/jmapclient/movemessage/)(string, string, string, CancellationToken) | 在两个文件夹之间移动，同时保留所有其他成员关系。 |
| [MoveMessageAsync](../../aspose.email.clients.jmap/jmapclient/movemessageasync/)(string, string, string, CancellationToken) | 在工作线程上运行 MoveMessage，并支持 HTTP I/O 的取消。 |
| [RemoveMessageFromFolder](../../aspose.email.clients.jmap/jmapclient/removemessagefromfolder/)(string, string, CancellationToken) | 仅移除指定的文件夹成员关系。 |
| [RemoveMessageFromFolderAsync](../../aspose.email.clients.jmap/jmapclient/removemessagefromfolderasync/)(string, string, CancellationToken) | 在工作线程上运行 RemoveMessageFromFolder，并支持 HTTP I/O 的取消。 |
| [RenameFolder](../../aspose.email.clients.jmap/jmapclient/renamefolder/)(string, string, CancellationToken) | 重命名由服务器 ID 标识的文件夹。 |
| [RenameFolderAsync](../../aspose.email.clients.jmap/jmapclient/renamefolderasync/)(string, string, CancellationToken) | 在工作线程上运行 RenameFolder，并支持取消 HTTP I/O。 |
| [Send](../../aspose.email.clients.jmap/jmapclient/send/)(MailMessage, string, string, CancellationToken) | 导入并提交带有明确选择的身份和草稿文件夹的 MailMessage。 |
| [SendAsync](../../aspose.email.clients.jmap/jmapclient/sendasync/)(MailMessage, string, string, CancellationToken) | 在工作线程上运行 Send，并支持取消 HTTP I/O。 |
| [SetMessageKeyword](../../aspose.email.clients.jmap/jmapclient/setmessagekeyword/)(string, string, bool, CancellationToken) | 添加或删除关键字，而不替换其他关键字。 |
| [SetMessageKeywordAsync](../../aspose.email.clients.jmap/jmapclient/setmessagekeywordasync/)(string, string, bool, CancellationToken) | 在工作线程上运行 SetMessageKeyword，并支持取消 HTTP I/O。 |

## 备注

实例旨在顺序使用。对于并发操作请创建单独的客户端。消息 Blob 会缓存在内存中。客户端永不自动重试变更。

### 另请参见

* namespace [Aspose.Email.Clients.Jmap](../../aspose.email.clients.jmap/)
* assembly [Aspose.Email](../../)


