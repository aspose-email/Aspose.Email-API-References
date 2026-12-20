---
title: "Pop3Client.DeleteMessageAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Pop3Client 方法。删除消息"
type: docs
weight: 80
url: /zh/net/aspose.email.clients.pop3/pop3client/deletemessageasync/
---
## DeleteMessageAsync(IConnection, int) {#deletemessageasync}

删除消息

```csharp
public Task DeleteMessageAsync(IConnection connection, int sequenceNumber)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sequenceNumber | Int32 | 消息的序列号 |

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

## DeleteMessageAsync(IConnection, string) {#deletemessageasync_2}

删除消息

```csharp
public Task DeleteMessageAsync(IConnection connection, string uniqueId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| uniqueId | 字符串 | 消息的唯一标识符 |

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

## DeleteMessageAsync(int) {#deletemessageasync_4}

删除消息

```csharp
public Task DeleteMessageAsync(int sequenceNumber)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | Int32 | 消息的序列号 |

### 返回值

任务对象，带有此操作的委托

## 备注

POP3 服务器将消息标记为已删除。POP3 服务器实际上不会删除该消息，直到 POP3 会话进入 UPDATE 状态。

### 另请参见

* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessageAsync(string) {#deletemessageasync_6}

删除消息

```csharp
public Task DeleteMessageAsync(string uniqueId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | 字符串 | 消息的唯一标识符 |

### 返回值

任务对象，带有此操作的委托

## 备注

POP3 服务器将消息标记为已删除。POP3 服务器实际上不会删除该消息，直到 POP3 会话进入 UPDATE 状态。

### 另请参见

* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessageAsync(IConnection, int, CancellationToken) {#deletemessageasync_1}

删除消息

```csharp
public Task DeleteMessageAsync(IConnection connection, int sequenceNumber, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sequenceNumber | Int32 | 消息的序列号 |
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

## DeleteMessageAsync(IConnection, string, CancellationToken) {#deletemessageasync_3}

删除消息

```csharp
public Task DeleteMessageAsync(IConnection connection, string uniqueId, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| uniqueId | 字符串 | 消息的唯一标识符 |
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

## DeleteMessageAsync(int, CancellationToken) {#deletemessageasync_5}

删除消息

```csharp
public Task DeleteMessageAsync(int sequenceNumber, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | Int32 | 消息的序列号 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

## 备注

POP3 服务器将消息标记为已删除。POP3 服务器实际上不会删除该消息，直到 POP3 会话进入 UPDATE 状态。

### 另请参见

* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessageAsync(string, CancellationToken) {#deletemessageasync_7}

删除消息

```csharp
public Task DeleteMessageAsync(string uniqueId, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | 字符串 | 消息的唯一标识符 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

## 备注

POP3 服务器将消息标记为已删除。POP3 服务器实际上不会删除该消息，直到 POP3 会话进入 UPDATE 状态。

### 另请参见

* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)


