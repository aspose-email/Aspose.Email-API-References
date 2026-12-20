---
title: "Pop3Client.DeleteMessagesAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Pop3Client 方法。删除所有邮件"
type: docs
weight: 100
url: /zh/net/aspose.email.clients.pop3/pop3client/deletemessagesasync/
---
## DeleteMessagesAsync(IConnection) {#deletemessagesasync_1}

删除所有消息

```csharp
public Task DeleteMessagesAsync(IConnection connection)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |

### 返回值

任务对象，带有此操作的委托

## 备注

POP3 服务器将消息标记为已删除。POP3 服务器实际上不会删除该消息，直到 POP3 会话进入 UPDATE 状态。

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync() {#deletemessagesasync}

删除所有消息

```csharp
public Task DeleteMessagesAsync()
```

### 返回值

任务对象，带有此操作的委托

## 备注

POP3 服务器将消息标记为已删除。POP3 服务器实际上不会删除该消息，直到 POP3 会话进入 UPDATE 状态。

### 另请参见

* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(IConnection, CancellationToken) {#deletemessagesasync_2}

删除所有消息

```csharp
public Task DeleteMessagesAsync(IConnection connection, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

## 备注

POP3 服务器将消息标记为已删除。POP3 服务器实际上不会删除该消息，直到 POP3 会话进入 UPDATE 状态。

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessagesAsync(CancellationToken) {#deletemessagesasync_3}

删除所有消息

```csharp
public Task DeleteMessagesAsync(CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

## 备注

POP3 服务器将消息标记为已删除。POP3 服务器实际上不会删除该消息，直到 POP3 会话进入 UPDATE 状态。

### 另请参见

* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)


