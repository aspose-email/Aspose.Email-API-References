---
title: "Pop3Client.DeleteMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Pop3Client 方法。删除消息"
type: docs
weight: 70
url: /zh/net/aspose.email.clients.pop3/pop3client/deletemessage/
---
## DeleteMessage(IConnection, int) {#deletemessage}

删除消息

```csharp
public void DeleteMessage(IConnection connection, int sequenceNumber)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sequenceNumber | Int32 | 消息的序列号 |

## 备注

POP3 服务器将消息标记为已删除。POP3 服务器实际上不会删除该消息，直到 POP3 会话进入 UPDATE 状态。

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(IConnection, string) {#deletemessage_1}

删除消息

```csharp
public void DeleteMessage(IConnection connection, string uniqueId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| uniqueId | 字符串 | 消息的唯一标识符 |

## 备注

POP3 服务器将消息标记为已删除。POP3 服务器实际上不会删除该消息，直到 POP3 会话进入 UPDATE 状态。

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(int) {#deletemessage_2}

删除消息

```csharp
public void DeleteMessage(int sequenceNumber)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | Int32 | 消息的序列号 |

## 备注

POP3 服务器将消息标记为已删除。POP3 服务器实际上不会删除该消息，直到 POP3 会话进入 UPDATE 状态。

### 另请参见

* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(string) {#deletemessage_3}

删除消息

```csharp
public void DeleteMessage(string uniqueId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | 字符串 | 消息的唯一标识符 |

## 备注

POP3 服务器将消息标记为已删除。POP3 服务器实际上不会删除该消息，直到 POP3 会话进入 UPDATE 状态。

### 另请参见

* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)


