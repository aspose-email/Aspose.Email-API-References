---
title: "ImapClient.DeleteMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ImapClient 方法。将具有指定序列号的消息标记为已删除"
type: docs
weight: 570
url: /zh/net/aspose.email.clients.imap/imapclient/deletemessage/
---
## DeleteMessage(IConnection, int) {#deletemessage}

将具有指定序列号的消息标记为已删除

```csharp
public void DeleteMessage(IConnection connection, int sequenceNumber)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sequenceNumber | Int32 | 消息的序列号 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(IConnection, string) {#deletemessage_2}

将具有指定序列号的消息标记为已删除

```csharp
public void DeleteMessage(IConnection connection, string uniqueId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| uniqueId | 字符串 | 消息的 uid |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(int) {#deletemessage_6}

将具有指定序列号的消息标记为已删除

```csharp
public void DeleteMessage(int sequenceNumber)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | Int32 | 消息的序列号 |

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(string) {#deletemessage_8}

将具有指定序列号的消息标记为已删除

```csharp
public void DeleteMessage(string uniqueId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | 字符串 | 消息的 uid |

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(IConnection, int, long) {#deletemessage_1}

将具有指定序列号的消息标记为已删除

```csharp
public void DeleteMessage(IConnection connection, int sequenceNumber, long modificationSequence)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sequenceNumber | Int32 | 消息的序列号 |
| modificationSequence | Int64 | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(IConnection, string, long) {#deletemessage_4}

将具有指定唯一标识符的消息标记为已删除

```csharp
public void DeleteMessage(IConnection connection, string uniqueId, long modificationSequence)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| uniqueId | 字符串 | 消息的 uid |
| modificationSequence | Int64 | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(int, long) {#deletemessage_7}

将具有指定序列号的消息标记为已删除

```csharp
public void DeleteMessage(int sequenceNumber, long modificationSequence)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | Int32 | 消息的序列号 |
| modificationSequence | Int64 | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(string, long) {#deletemessage_10}

将具有指定唯一标识符的消息标记为已删除

```csharp
public void DeleteMessage(string uniqueId, long modificationSequence)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | 字符串 | 消息的 uid |
| modificationSequence | Int64 | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(string, bool) {#deletemessage_9}

将具有指定唯一标识符的消息标记为已删除，并在用户指定时提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

```csharp
public void DeleteMessage(string uniqueId, bool commitNow)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | 字符串 | 消息的 uid |
| commitNow | 布尔 | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(IConnection, string, bool) {#deletemessage_3}

将具有指定唯一标识符的消息标记为已删除，并在用户指定时提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

```csharp
public void DeleteMessage(IConnection connection, string uniqueId, bool commitNow)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| uniqueId | 字符串 | 消息的 uid |
| commitNow | 布尔 | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(string, long, bool) {#deletemessage_11}

将具有指定唯一标识符的消息标记为已删除，并在用户指定时提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

```csharp
public void DeleteMessage(string uniqueId, long modificationSequence, bool commitNow)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | 字符串 | 消息的 uid |
| modificationSequence | Int64 | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 布尔 | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(IConnection, string, long, bool) {#deletemessage_5}

将具有指定唯一标识符的消息标记为已删除，并在用户指定时提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

```csharp
public void DeleteMessage(IConnection connection, string uniqueId, long modificationSequence, 
    bool commitNow)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| uniqueId | 字符串 | 消息的 uid |
| modificationSequence | Int64 | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 布尔 | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


