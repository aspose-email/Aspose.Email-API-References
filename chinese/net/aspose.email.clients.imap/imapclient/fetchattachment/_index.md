---
title: "ImapClient.FetchAttachment"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ImapClient 方法。获取指定的附件"
type: docs
weight: 640
url: /zh/net/aspose.email.clients.imap/imapclient/fetchattachment/
---
## FetchAttachment(IConnection, int, string) {#fetchattachment}

获取指定的附件

```csharp
public Attachment FetchAttachment(IConnection connection, int sequenceNumber, string attachmentName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sequenceNumber | Int32 | 消息的序列号 |
| attachmentName | 字符串 | 附件的名称 |

### 返回值

[`Attachment`](../../../aspose.email/attachment/) that represents attachment

### 另请参见

* class [Attachment](../../../aspose.email/attachment/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchAttachment(int, string) {#fetchattachment_1}

获取指定的附件

```csharp
public Attachment FetchAttachment(int sequenceNumber, string attachmentName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | Int32 | 消息的序列号 |
| attachmentName | 字符串 | 附件的名称 |

### 返回值

[`Attachment`](../../../aspose.email/attachment/) that represents attachment

### 另请参见

* class [Attachment](../../../aspose.email/attachment/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


