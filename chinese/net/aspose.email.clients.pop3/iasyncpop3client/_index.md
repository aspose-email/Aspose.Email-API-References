---
title: "接口 IAsyncPop3Client"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Pop3.IAsyncPop3Client 接口。允许应用程序使用邮局协议版本 3 POP3 访问和操作消息。"
type: docs
weight: 15770
url: /zh/net/aspose.email.clients.pop3/iasyncpop3client/
---
## IAsyncPop3Client interface

允许应用程序使用邮局协议版本 3（POP3）访问和操作消息。

```csharp
public interface IAsyncPop3Client : IDisposable
```

## 方法

| 名称 | 描述 |
| --- | --- |
| [CommitDeletesAsync](../../aspose.email.clients.pop3/iasyncpop3client/commitdeletesasync/)(int, IConnection, CancellationToken) | 提交删除操作 |
| [DeleteMessageAsync](../../aspose.email.clients.pop3/iasyncpop3client/deletemessageasync/#deletemessageasync)(int, IConnection, CancellationToken) | 删除消息 |
| [DeleteMessageAsync](../../aspose.email.clients.pop3/iasyncpop3client/deletemessageasync/#deletemessageasync_1)(string, IConnection, CancellationToken) | 删除消息 |
| [DeleteMessagesAsync](../../aspose.email.clients.pop3/iasyncpop3client/deletemessagesasync/)(IConnection, CancellationToken) | 删除所有消息 |
| [FetchMessageAsync](../../aspose.email.clients.pop3/iasyncpop3client/fetchmessageasync/#fetchmessageasync)(int, IConnection, CancellationToken) | 获取消息 |
| [FetchMessageAsync](../../aspose.email.clients.pop3/iasyncpop3client/fetchmessageasync/#fetchmessageasync_1)(string, IConnection, CancellationToken) | 获取消息 |
| [FetchMessagesAsync](../../aspose.email.clients.pop3/iasyncpop3client/fetchmessagesasync/#fetchmessagesasync)(IEnumerable&lt;int&gt;, IConnection, CancellationToken) | 异步获取消息 |
| [FetchMessagesAsync](../../aspose.email.clients.pop3/iasyncpop3client/fetchmessagesasync/#fetchmessagesasync_1)(IEnumerable&lt;string&gt;, IConnection, CancellationToken) | 异步获取消息 |
| [GetMailboxInfoAsync](../../aspose.email.clients.pop3/iasyncpop3client/getmailboxinfoasync/)(bool, IConnection, CancellationToken) | 获取邮箱状态信息 |
| [GetMailboxSizeAsync](../../aspose.email.clients.pop3/iasyncpop3client/getmailboxsizeasync/)(IConnection, CancellationToken) | 获取邮箱大小 |
| [GetMessageCountAsync](../../aspose.email.clients.pop3/iasyncpop3client/getmessagecountasync/)(bool, IConnection, CancellationToken) | 获取消息数量 |
| [GetMessageHeadersAsync](../../aspose.email.clients.pop3/iasyncpop3client/getmessageheadersasync/#getmessageheadersasync)(int, IConnection, CancellationToken) | 获取消息头部 |
| [GetMessageHeadersAsync](../../aspose.email.clients.pop3/iasyncpop3client/getmessageheadersasync/#getmessageheadersasync_1)(string, IConnection, CancellationToken) | 获取消息头部 |
| [GetMessageInfoAsync](../../aspose.email.clients.pop3/iasyncpop3client/getmessageinfoasync/#getmessageinfoasync)(int, Pop3ListFields, IConnection, CancellationToken) | 获取该消息的信息 |
| [GetMessageInfoAsync](../../aspose.email.clients.pop3/iasyncpop3client/getmessageinfoasync/#getmessageinfoasync_1)(string, Pop3ListFields, IConnection, CancellationToken) | 获取该消息的信息 |
| [GetMessageSizeAsync](../../aspose.email.clients.pop3/iasyncpop3client/getmessagesizeasync/#getmessagesizeasync)(int, IConnection, CancellationToken) | 获取消息大小 |
| [GetMessageSizeAsync](../../aspose.email.clients.pop3/iasyncpop3client/getmessagesizeasync/#getmessagesizeasync_1)(string, IConnection, CancellationToken) | 获取消息大小 |
| [GetMessageUniqueIdAsync](../../aspose.email.clients.pop3/iasyncpop3client/getmessageuniqueidasync/)(int, IConnection, CancellationToken) | 获取消息唯一标识 |
| [ListMessagesAsync](../../aspose.email.clients.pop3/iasyncpop3client/listmessagesasync/)(Pop3ListFields, bool, MailQuery, IConnection, CancellationToken) | 列出消息。 |
| [LoadMessageInfoListAsync](../../aspose.email.clients.pop3/iasyncpop3client/loadmessageinfolistasync/)(Pop3LoadMessageInfoList) | 加载 Pop3MessageInfo 列表 |
| [NoopAsync](../../aspose.email.clients.pop3/iasyncpop3client/noopasync/)(IConnection, CancellationToken) | 'No operation' 命令 |
| [SaveMessageAsync](../../aspose.email.clients.pop3/iasyncpop3client/savemessageasync/)(Pop3SaveMessage) | 获取并将消息保存为流 |
| [UndeleteMessagesAsync](../../aspose.email.clients.pop3/iasyncpop3client/undeletemessagesasync/)(IConnection, CancellationToken) | 恢复已删除的消息。如果有任何消息被 POP3 服务器标记为已删除，则会取消标记。 |
| [ValidateCredentialsAsync](../../aspose.email.clients.pop3/iasyncpop3client/validatecredentialsasync/)(IConnection, CancellationToken) | 执行凭据验证 |

### 另请参见

* namespace [Aspose.Email.Clients.Pop3](../../aspose.email.clients.pop3/)
* assembly [Aspose.Email](../../)


