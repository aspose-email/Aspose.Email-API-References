---
title: "ImapClient.UnselectFolder"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ImapClient 方法。永久删除当前选定文件夹中标记为已删除的所有消息，并移除该文件夹的 selectedstate"
type: docs
weight: 1260
url: /zh/net/aspose.email.clients.imap/imapclient/unselectfolder/
---
## UnselectFolder(IConnection) {#unselectfolder_1}

永久删除当前选定文件夹中标记为已删除的所有邮件，并移除该文件夹的已选状态。

```csharp
public void UnselectFolder(IConnection connection)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## UnselectFolder() {#unselectfolder}

永久删除当前选定文件夹中标记为已删除的所有邮件，并移除该文件夹的已选状态。

```csharp
public void UnselectFolder()
```

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## UnselectFolder(IConnection, bool) {#unselectfolder_2}

取消选中当前已选的文件夹。如果 doNotExpunge 属性为 true，则所有标记为已删除的邮件将被移除；否则删除操作被取消。请注意，此操作仅在服务器支持 RFC3691 时有效。查看更多 https://tools.ietf.org/html/rfc3691

```csharp
public void UnselectFolder(IConnection connection, bool doNotExpunge)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| doNotExpunge | 布尔 | 指定是否应删除标记为已删除的消息。 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## UnselectFolder(bool) {#unselectfolder_3}

取消选中当前已选的文件夹。如果 doNotExpunge 属性为 true，则所有标记为已删除的邮件将被移除；否则删除操作被取消。请注意，此操作仅在服务器支持 RFC3691 时有效。查看更多 https://tools.ietf.org/html/rfc3691

```csharp
public void UnselectFolder(bool doNotExpunge)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| doNotExpunge | 布尔 | 指定是否应删除标记为已删除的消息。 |

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


