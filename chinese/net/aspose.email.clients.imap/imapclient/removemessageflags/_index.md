---
title: "ImapClient.RemoveMessageFlags"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ImapClient 方法。移除邮件的标志"
type: docs
weight: 1000
url: /zh/net/aspose.email.clients.imap/imapclient/removemessageflags/
---
## RemoveMessageFlags(IEnumerable&lt;ImapMessageInfo&gt;, ImapMessageFlags) {#removemessageflags_18}

移除消息的标记

```csharp
public void RemoveMessageFlags(IEnumerable<ImapMessageInfo> messageInfoSet, ImapMessageFlags flags)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | ImapMessageInfo 的集合 |
| 标志 | ImapMessageFlags | 要更改的标志 |

### 另请参见

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(IConnection, IEnumerable&lt;ImapMessageInfo&gt;, ImapMessageFlags) {#removemessageflags_4}

移除消息的标记

```csharp
public void RemoveMessageFlags(IConnection connection, IEnumerable<ImapMessageInfo> messageInfoSet, 
    ImapMessageFlags flags)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| messageInfoSet | IEnumerable`1 | ImapMessageInfo 的集合 |
| 标志 | ImapMessageFlags | 要更改的标志 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(IEnumerable&lt;ImapMessageInfo&gt;, ImapMessageFlags, long) {#removemessageflags_19}

移除消息的标记

```csharp
public void RemoveMessageFlags(IEnumerable<ImapMessageInfo> messageInfoSet, ImapMessageFlags flags, 
    long modificationSequence)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | ImapMessageInfo 的集合 |
| 标志 | ImapMessageFlags | 要更改的标志 |
| modificationSequence | Int64 | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

### 另请参见

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(IConnection, IEnumerable&lt;ImapMessageInfo&gt;, ImapMessageFlags, long) {#removemessageflags_5}

移除消息的标记

```csharp
public void RemoveMessageFlags(IConnection connection, IEnumerable<ImapMessageInfo> messageInfoSet, 
    ImapMessageFlags flags, long modificationSequence)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| messageInfoSet | IEnumerable`1 | ImapMessageInfo 的集合 |
| 标志 | ImapMessageFlags | 要更改的标志 |
| modificationSequence | Int64 | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(IConnection, int, ImapMessageFlags) {#removemessageflags}

移除消息的标记

```csharp
public void RemoveMessageFlags(IConnection connection, int sequenceNumber, ImapMessageFlags flags)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sequenceNumber | Int32 | 消息的序列号 |
| 标志 | ImapMessageFlags | 要添加的标志 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(IConnection, string, ImapMessageFlags) {#removemessageflags_10}

移除消息的标记

```csharp
public void RemoveMessageFlags(IConnection connection, string uniqueId, ImapMessageFlags flags)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| uniqueId | 字符串 | 消息的唯一标识符 |
| 标志 | ImapMessageFlags | 要添加的标志 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(int, ImapMessageFlags) {#removemessageflags_14}

移除消息的标记

```csharp
public void RemoveMessageFlags(int sequenceNumber, ImapMessageFlags flags)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | Int32 | 消息的序列号 |
| 标志 | ImapMessageFlags | 要添加的标志 |

### 另请参见

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(string, ImapMessageFlags) {#removemessageflags_24}

移除消息的标记

```csharp
public void RemoveMessageFlags(string uniqueId, ImapMessageFlags flags)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | 字符串 | 消息的唯一标识符 |
| 标志 | ImapMessageFlags | 要添加的标志 |

### 另请参见

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(IConnection, int, ImapMessageFlags, long) {#removemessageflags_1}

移除消息的标记

```csharp
public void RemoveMessageFlags(IConnection connection, int sequenceNumber, ImapMessageFlags flags, 
    long modificationSequence)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sequenceNumber | Int32 | 消息的序列号 |
| 标志 | ImapMessageFlags | 要添加的标志 |
| modificationSequence | Int64 | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(IConnection, string, ImapMessageFlags, long) {#removemessageflags_11}

移除消息的标记

```csharp
public void RemoveMessageFlags(IConnection connection, string uniqueId, ImapMessageFlags flags, 
    long modificationSequence)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| uniqueId | 字符串 | 消息的唯一标识符 |
| 标志 | ImapMessageFlags | 要添加的标志 |
| modificationSequence | Int64 | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(int, ImapMessageFlags, long) {#removemessageflags_15}

移除消息的标记

```csharp
public void RemoveMessageFlags(int sequenceNumber, ImapMessageFlags flags, 
    long modificationSequence)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | Int32 | 消息的序列号 |
| 标志 | ImapMessageFlags | 要添加的标志 |
| modificationSequence | Int64 | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

### 另请参见

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(string, ImapMessageFlags, long) {#removemessageflags_25}

移除消息的标记

```csharp
public void RemoveMessageFlags(string uniqueId, ImapMessageFlags flags, long modificationSequence)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | 字符串 | 消息的唯一标识符 |
| 标志 | ImapMessageFlags | 要添加的标志 |
| modificationSequence | Int64 | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

### 另请参见

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(string, string, ImapMessageFlags) {#removemessageflags_26}

移除消息的标记

```csharp
public void RemoveMessageFlags(string startUid, string endUid, ImapMessageFlags flags)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startUid | 字符串 | 邮件列表的起始 UID |
| endUid | 字符串 | 邮件列表的结束 UID |
| 标志 | ImapMessageFlags | 要更改的标志 |

### 另请参见

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(int, int, ImapMessageFlags) {#removemessageflags_16}

移除消息的标记

```csharp
public void RemoveMessageFlags(int startSequence, int endSequence, ImapMessageFlags flags)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startSequence | Int32 | 邮件列表的起始序列号 |
| endSequence | Int32 | 邮件列表的结束序列号 |
| 标志 | ImapMessageFlags | 要删除的标志 |

### 另请参见

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(IConnection, string, string, ImapMessageFlags) {#removemessageflags_12}

移除消息的标记

```csharp
public void RemoveMessageFlags(IConnection connection, string startUid, string endUid, 
    ImapMessageFlags flags)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| startUid | 字符串 | 邮件列表的起始 UID |
| endUid | 字符串 | 邮件列表的结束 UID |
| 标志 | ImapMessageFlags | 要更改的标志 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(IConnection, int, int, ImapMessageFlags) {#removemessageflags_2}

移除消息的标记

```csharp
public void RemoveMessageFlags(IConnection connection, int startSequence, int endSequence, 
    ImapMessageFlags flags)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| startSequence | Int32 | 邮件列表的起始序列号 |
| endSequence | Int32 | 邮件列表的结束序列号 |
| 标志 | ImapMessageFlags | 要删除的标志 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(string, string, ImapMessageFlags, long) {#removemessageflags_27}

移除消息的标记

```csharp
public void RemoveMessageFlags(string startUid, string endUid, ImapMessageFlags flags, 
    long modificationSequence)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startUid | 字符串 | 邮件列表的起始 UID |
| endUid | 字符串 | 邮件列表的结束 UID |
| 标志 | ImapMessageFlags | 要更改的标志 |
| modificationSequence | Int64 | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

### 另请参见

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(int, int, ImapMessageFlags, long) {#removemessageflags_17}

移除消息的标记

```csharp
public void RemoveMessageFlags(int startSequence, int endSequence, ImapMessageFlags flags, 
    long modificationSequence)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startSequence | Int32 | 邮件列表的起始序列号 |
| endSequence | Int32 | 邮件列表的结束序列号 |
| 标志 | ImapMessageFlags | 要删除的标志 |
| modificationSequence | Int64 | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

### 另请参见

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(IConnection, string, string, ImapMessageFlags, long) {#removemessageflags_13}

移除消息的标记

```csharp
public void RemoveMessageFlags(IConnection connection, string startUid, string endUid, 
    ImapMessageFlags flags, long modificationSequence)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| startUid | 字符串 | 邮件列表的起始 UID |
| endUid | 字符串 | 邮件列表的结束 UID |
| 标志 | ImapMessageFlags | 要更改的标志 |
| modificationSequence | Int64 | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(IConnection, int, int, ImapMessageFlags, long) {#removemessageflags_3}

移除消息的标记

```csharp
public void RemoveMessageFlags(IConnection connection, int startSequence, int endSequence, 
    ImapMessageFlags flags, long modificationSequence)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| startSequence | Int32 | 邮件列表的起始序列号 |
| endSequence | Int32 | 邮件列表的结束序列号 |
| 标志 | ImapMessageFlags | 要删除的标志 |
| modificationSequence | Int64 | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(IEnumerable&lt;string&gt;, ImapMessageFlags) {#removemessageflags_22}

移除消息的标记

```csharp
public void RemoveMessageFlags(IEnumerable<string> uidSet, ImapMessageFlags flags)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uidSet | IEnumerable`1 | 邮件的 UID 集合 |
| 标志 | ImapMessageFlags | 要更改的标志 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | UidSet 不应为 null 或为空。 |

### 另请参见

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(IEnumerable&lt;int&gt;, ImapMessageFlags) {#removemessageflags_20}

移除消息的标记

```csharp
public void RemoveMessageFlags(IEnumerable<int> sequenceSet, ImapMessageFlags flags)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceSet | IEnumerable`1 | 邮件的序列号集合 |
| 标志 | ImapMessageFlags | 要删除的标志 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | SequenceSet 不应为 null 或为空。 |

### 另请参见

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(IConnection, IEnumerable&lt;string&gt;, ImapMessageFlags) {#removemessageflags_8}

移除消息的标记

```csharp
public void RemoveMessageFlags(IConnection connection, IEnumerable<string> uidSet, 
    ImapMessageFlags flags)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| uidSet | IEnumerable`1 | 邮件的 UID 集合 |
| 标志 | ImapMessageFlags | 要更改的标志 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | UidSet 不应为 null 或为空。 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(IConnection, IEnumerable&lt;int&gt;, ImapMessageFlags) {#removemessageflags_6}

移除消息的标记

```csharp
public void RemoveMessageFlags(IConnection connection, IEnumerable<int> sequenceSet, 
    ImapMessageFlags flags)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sequenceSet | IEnumerable`1 | 邮件的序列号集合 |
| 标志 | ImapMessageFlags | 要删除的标志 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | SequenceSet 不应为 null 或为空。 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(IEnumerable&lt;string&gt;, ImapMessageFlags, long) {#removemessageflags_23}

移除消息的标记

```csharp
public void RemoveMessageFlags(IEnumerable<string> uidSet, ImapMessageFlags flags, 
    long modificationSequence)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uidSet | IEnumerable`1 | 邮件的 UID 集合 |
| 标志 | ImapMessageFlags | 要更改的标志 |
| modificationSequence | Int64 | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | UidSet 不应为 null 或为空。 |

### 另请参见

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(IEnumerable&lt;int&gt;, ImapMessageFlags, long) {#removemessageflags_21}

移除消息的标记

```csharp
public void RemoveMessageFlags(IEnumerable<int> sequenceSet, ImapMessageFlags flags, 
    long modificationSequence)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceSet | IEnumerable`1 | 邮件的序列号集合 |
| 标志 | ImapMessageFlags | 要删除的标志 |
| modificationSequence | Int64 | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | SequenceSet 不应为 null 或为空。 |

### 另请参见

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(IConnection, IEnumerable&lt;string&gt;, ImapMessageFlags, long) {#removemessageflags_9}

移除消息的标记

```csharp
public void RemoveMessageFlags(IConnection connection, IEnumerable<string> uidSet, 
    ImapMessageFlags flags, long modificationSequence)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| uidSet | IEnumerable`1 | 消息的 UID 集合 |
| 标志 | ImapMessageFlags | 要更改的标志 |
| modificationSequence | Int64 | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | UidSet 不应为 null 或为空。 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RemoveMessageFlags(IConnection, IEnumerable&lt;int&gt;, ImapMessageFlags, long) {#removemessageflags_7}

移除消息的标记

```csharp
public void RemoveMessageFlags(IConnection connection, IEnumerable<int> sequenceSet, 
    ImapMessageFlags flags, long modificationSequence)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sequenceSet | IEnumerable`1 | 邮件的序列号集合 |
| 标志 | ImapMessageFlags | 要删除的标志 |
| modificationSequence | Int64 | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | SequenceSet 不应为 null 或为空。 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


