---
title: "ImapClient.CommitDeletes"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ImapClient 方法。提交删除操作。此方法仅在服务器支持 UIDPLUS 扩展时可用。请阅读更多 https//tools.ietf.org/html/rfc4315"
type: docs
weight: 470
url: /zh/net/aspose.email.clients.imap/imapclient/commitdeletes/
---
## CommitDeletes(string) {#commitdeletes_8}

提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

```csharp
public void CommitDeletes(string uniqueId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | 字符串 | 消息的 uid |

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## CommitDeletes(string, string) {#commitdeletes_9}

提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

```csharp
public void CommitDeletes(string startUid, string endUid)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startUid | 字符串 | 邮件列表的起始 UID |
| endUid | 字符串 | 邮件列表的结束 UID |

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## CommitDeletes(IConnection, IEnumerable&lt;string&gt;) {#commitdeletes_3}

提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

```csharp
public void CommitDeletes(IConnection connection, IEnumerable<string> uidSet)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| uidSet | IEnumerable`1 | 消息的唯一标识符集合 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## CommitDeletes(IConnection, string) {#commitdeletes_4}

提交删除操作

```csharp
public void CommitDeletes(IConnection connection, string uniqueId)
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

## CommitDeletes(IConnection, string, string) {#commitdeletes_5}

提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

```csharp
public void CommitDeletes(IConnection connection, string startUid, string endUid)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| startUid | 字符串 | 邮件列表的起始 UID |
| endUid | 字符串 | 邮件列表的结束 UID |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## CommitDeletes(IConnection) {#commitdeletes_1}

提交删除操作

```csharp
public void CommitDeletes(IConnection connection)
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

## CommitDeletes(IConnection, int) {#commitdeletes_2}

提交删除操作

```csharp
public void CommitDeletes(IConnection connection, int sleep)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 睡眠 | Int32 | 完成操作的等待时间（毫秒） |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## CommitDeletes() {#commitdeletes}

提交删除操作

```csharp
public void CommitDeletes()
```

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## CommitDeletes(int) {#commitdeletes_6}

提交删除操作

```csharp
public void CommitDeletes(int sleep)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 睡眠 | Int32 | 完成操作的等待时间（毫秒） |

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## CommitDeletes(IEnumerable&lt;string&gt;) {#commitdeletes_7}

提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

```csharp
public void CommitDeletes(IEnumerable<string> uidSet)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uidSet | IEnumerable`1 | 消息的唯一标识符集合 |

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


