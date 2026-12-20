---
title: "IGmailClient.DeleteMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGmailClient 方法。将指定的邮件移动到垃圾箱（如果 moveToTrash 为 true），否则永久删除"
type: docs
weight: 160
url: /zh/net/aspose.email.clients.google/igmailclient/deletemessage/
---
## DeleteMessage(string, bool) {#deletemessage_1}

如果 moveToTrash 为 true，则将指定的消息移动到垃圾箱；如果为 false，则永久删除。

```csharp
public void DeleteMessage(string id, bool moveToTrash)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | 字符串 | 要移动到垃圾箱或删除的邮件 ID。 |
| moveToTrash | 布尔 | 如果为 true，则将指定的邮件移动到垃圾箱；如果为 false，则永久删除。 |

### 另请参见

* interface [IGmailClient](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(string) {#deletemessage}

立即并永久删除指定的消息。此操作无法撤销。建议改用带参数 moveToTrash 的重写方法 DeleteMessage。

```csharp
public void DeleteMessage(string id)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | 字符串 | 要删除的邮件 ID。 |

### 另请参见

* interface [IGmailClient](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclient/)
* assembly [Aspose.Email](../../../)


