---
title: "IAsyncImapClient.ListMessagesAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncImapClient 方法。获取指定文件夹中的消息列表"
type: docs
weight: 240
url: /zh/net/aspose.email.clients.imap/iasyncimapclient/listmessagesasync/
---
## ListMessagesAsync(string, long, bool, IEnumerable&lt;string&gt;, IConnection, CancellationToken) {#listmessagesasync_1}

获取指定文件夹中的消息列表

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(string folderName = null, 
    long modificationSequence = 0, bool retrieveRecursively = false, 
    IEnumerable<string> messageExtraFields = null, IConnection connection = null, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | 字符串 | 与服务器的连接 |
| folderName | Int64 | 用于检索消息的文件夹。 |
| modificationSequence | 布尔 | 修改序列 |
| retrieveRecursively | IEnumerable`1 | 指示是否需要递归检索消息。 |
| messageExtraFields | IConnection | 将请求的消息的额外参数列表。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(MailQuery, string, int, IConnection, CancellationToken) {#listmessagesasync}

获取当前文件夹中的消息列表。

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(MailQuery query, string folderName = null, 
    int maxNumberOfMessages = 0, IConnection connection = null, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | MailQuery | 与服务器的连接 |
| folderName | 字符串 | 消息位置 |
| query | Int32 | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 表示搜索查询。 |
| maxNumberOfMessages | IConnection | 最大消息数量。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

ImapMessageInfo 对象的集合。

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


