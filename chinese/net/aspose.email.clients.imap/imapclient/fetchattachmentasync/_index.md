---
title: "ImapClient.FetchAttachmentAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ImapClient 方法。获取指定的附件"
type: docs
weight: 650
url: /zh/net/aspose.email.clients.imap/imapclient/fetchattachmentasync/
---
## FetchAttachmentAsync(IConnection, int, string) {#fetchattachmentasync}

获取指定的附件

```csharp
public Task<Attachment> FetchAttachmentAsync(IConnection connection, int sequenceNumber, 
    string attachmentName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sequenceNumber | Int32 | 消息的序列号 |
| attachmentName | 字符串 | 附件的名称 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [Attachment](../../../aspose.email/attachment/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchAttachmentAsync(int, string) {#fetchattachmentasync_2}

获取指定的附件

```csharp
public Task<Attachment> FetchAttachmentAsync(int sequenceNumber, string attachmentName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | Int32 | 消息的序列号 |
| attachmentName | 字符串 | 附件的名称 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [Attachment](../../../aspose.email/attachment/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchAttachmentAsync(IConnection, int, string, CancellationToken) {#fetchattachmentasync_1}

获取指定的附件

```csharp
public Task<Attachment> FetchAttachmentAsync(IConnection connection, int sequenceNumber, 
    string attachmentName, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sequenceNumber | Int32 | 消息的序列号 |
| attachmentName | 字符串 | 附件的名称 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [Attachment](../../../aspose.email/attachment/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchAttachmentAsync(int, string, CancellationToken) {#fetchattachmentasync_3}

获取指定的附件

```csharp
public Task<Attachment> FetchAttachmentAsync(int sequenceNumber, string attachmentName, 
    CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | Int32 | 消息的序列号 |
| attachmentName | 字符串 | 附件的名称 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [Attachment](../../../aspose.email/attachment/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


