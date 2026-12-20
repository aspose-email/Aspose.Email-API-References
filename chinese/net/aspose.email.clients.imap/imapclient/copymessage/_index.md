---
title: "ImapClient.CopyMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ImapClient 方法。复制该消息"
type: docs
weight: 490
url: /zh/net/aspose.email.clients.imap/imapclient/copymessage/
---
## CopyMessage(IConnection, int, string) {#copymessage}

复制消息

```csharp
public string CopyMessage(IConnection connection, int sequenceNumber, string folderName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sequenceNumber | Int32 | 消息的序列号 |
| folderName | 字符串 | 要复制消息的文件夹名称 |

### 返回值

如果服务器支持 UIDPLUS 扩展，则返回已复制消息的唯一 ID；否则返回 null。请阅读更多 https://tools.ietf.org/html/rfc4315

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## CopyMessage(IConnection, string, string) {#copymessage_1}

复制消息

```csharp
public string CopyMessage(IConnection connection, string uniqueId, string folderName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| uniqueId | 字符串 | 消息的 uid |
| folderName | 字符串 | 要复制消息的文件夹名称 |

### 返回值

如果服务器支持 UIDPLUS 扩展，则返回已复制消息的唯一 ID；否则返回 null。请阅读更多 https://tools.ietf.org/html/rfc4315

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## CopyMessage(int, string) {#copymessage_2}

复制消息

```csharp
public string CopyMessage(int sequenceNumber, string folderName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | Int32 | 消息的序列号 |
| folderName | 字符串 | 要复制消息的文件夹名称 |

### 返回值

如果服务器支持 UIDPLUS 扩展，则返回已复制消息的唯一 ID；否则返回 null。请阅读更多 https://tools.ietf.org/html/rfc4315

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## CopyMessage(string, string) {#copymessage_3}

复制消息

```csharp
public string CopyMessage(string uniqueId, string folderName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | 字符串 | 消息的 uid |
| folderName | 字符串 | 要复制消息的文件夹名称 |

### 返回值

如果服务器支持 UIDPLUS 扩展，则返回已复制消息的唯一 ID；否则返回 null。请阅读更多 https://tools.ietf.org/html/rfc4315

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


