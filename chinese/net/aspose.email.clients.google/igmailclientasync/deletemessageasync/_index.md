---
title: "IGmailClientAsync.DeleteMessageAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGmailClientAsync 方法。异步按 ID 删除消息，默认将其移动到垃圾箱。"
type: docs
weight: 170
url: /zh/net/aspose.email.clients.google/igmailclientasync/deletemessageasync/
---
## DeleteMessageAsync(string, CancellationToken) {#deletemessageasync_1}

异步按 ID 删除消息，默认将其移动到垃圾箱。

```csharp
public Task DeleteMessageAsync(string id, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | 字符串 | 消息 ID。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。

### 另请参见

* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessageAsync(string, bool, CancellationToken) {#deletemessageasync}

异步按 ID 删除消息，可选择移动到垃圾箱。

```csharp
public Task DeleteMessageAsync(string id, bool moveToTrash, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | 字符串 | 消息 ID。 |
| moveToTrash | 布尔 | 是否将消息移动到垃圾箱。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。

### 另请参见

* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


