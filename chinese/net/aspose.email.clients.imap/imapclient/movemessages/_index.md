---
title: "ImapClient.MoveMessages"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ImapClient 方法。移动消息"
type: docs
weight: 960
url: /zh/net/aspose.email.clients.imap/imapclient/movemessages/
---
## MoveMessages(IEnumerable&lt;string&gt;, string, bool) {#movemessages_17}

移动消息

```csharp
public void MoveMessages(IEnumerable<string> uidSet, string folderName, bool commitDeletions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uidSet | IEnumerable`1 | 邮件的 UID 集合 |
| folderName | 字符串 | 要移动消息的文件夹名称 |
| commitDeletions | 布尔 | 指定是否应提交删除操作。 |

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## MoveMessages(IConnection, IEnumerable&lt;string&gt;, string) {#movemessages_6}

移动消息

```csharp
public void MoveMessages(IConnection connection, IEnumerable<string> uidSet, string folderName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| uidSet | IEnumerable`1 | 邮件的 UID 集合 |
| folderName | 字符串 | 要移动消息的文件夹名称 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## MoveMessages(IEnumerable&lt;string&gt;, string) {#movemessages_16}

移动消息

```csharp
public void MoveMessages(IEnumerable<string> uidSet, string folderName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uidSet | IEnumerable`1 | 邮件的 UID 集合 |
| folderName | 字符串 | 要移动消息的文件夹名称 |

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## MoveMessages(IConnection, IEnumerable&lt;ImapMessageInfo&gt;, string, bool) {#movemessages_3}

移动消息

```csharp
public void MoveMessages(IConnection connection, IEnumerable<ImapMessageInfo> messageInfoSet, 
    string folderName, bool commitDeletions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| messageInfoSet | IEnumerable`1 | ImapMessageInfo 的集合 |
| folderName | 字符串 | 要移动消息的文件夹名称 |
| commitDeletions | 布尔 | 指定是否应提交删除操作。 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## MoveMessages(IEnumerable&lt;ImapMessageInfo&gt;, string, bool) {#movemessages_13}

移动消息

```csharp
public void MoveMessages(IEnumerable<ImapMessageInfo> messageInfoSet, string folderName, 
    bool commitDeletions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | ImapMessageInfo 的集合 |
| folderName | 字符串 | 要移动消息的文件夹名称 |
| commitDeletions | 布尔 | 指定是否应提交删除操作。 |

### 另请参见

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## MoveMessages(IConnection, IEnumerable&lt;ImapMessageInfo&gt;, string) {#movemessages_2}

移动消息

```csharp
public void MoveMessages(IConnection connection, IEnumerable<ImapMessageInfo> messageInfoSet, 
    string folderName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| messageInfoSet | IEnumerable`1 | ImapMessageInfo 的集合 |
| folderName | 字符串 | 要移动消息的文件夹名称 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## MoveMessages(IEnumerable&lt;ImapMessageInfo&gt;, string) {#movemessages_12}

移动消息

```csharp
public void MoveMessages(IEnumerable<ImapMessageInfo> messageInfoSet, string folderName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | ImapMessageInfo 的集合 |
| folderName | 字符串 | 要移动消息的文件夹名称 |

### 另请参见

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## MoveMessages(IConnection, int, int, string, bool) {#movemessages_1}

移动 messaeg

```csharp
public void MoveMessages(IConnection connection, int startSequence, int endSequence, 
    string folderName, bool commitDeletions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| startSequence | Int32 | 邮件列表的起始序列号 |
| endSequence | Int32 | 邮件列表的结束序列号 |
| folderName | 字符串 | 要移动消息的文件夹名称 |
| commitDeletions | 布尔 | 指定是否应提交删除操作。 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## MoveMessages(int, int, string, bool) {#movemessages_11}

移动消息

```csharp
public void MoveMessages(int startSequence, int endSequence, string folderName, 
    bool commitDeletions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startSequence | Int32 | 邮件列表的起始序列号 |
| endSequence | Int32 | 邮件列表的结束序列号 |
| folderName | 字符串 | 要移动消息的文件夹名称 |
| commitDeletions | 布尔 | 指定是否应提交删除操作。 |

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## MoveMessages(IConnection, int, int, string) {#movemessages}

移动 messaeg

```csharp
public void MoveMessages(IConnection connection, int startSequence, int endSequence, 
    string folderName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| startSequence | Int32 | 邮件列表的起始序列号 |
| endSequence | Int32 | 邮件列表的结束序列号 |
| folderName | 字符串 | 要移动消息的文件夹名称 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## MoveMessages(int, int, string) {#movemessages_10}

移动消息

```csharp
public void MoveMessages(int startSequence, int endSequence, string folderName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startSequence | Int32 | 邮件列表的起始序列号 |
| endSequence | Int32 | 邮件列表的结束序列号 |
| folderName | 字符串 | 要移动消息的文件夹名称 |

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## MoveMessages(IConnection, IEnumerable&lt;int&gt;, string, bool) {#movemessages_5}

移动 messaeg

```csharp
public void MoveMessages(IConnection connection, IEnumerable<int> sequenceSet, string folderName, 
    bool commitDeletions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sequenceSet | IEnumerable`1 | 邮件的序列号集合 |
| folderName | 字符串 | 要移动消息的文件夹名称 |
| commitDeletions | 布尔 | 指定是否应提交删除操作。 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## MoveMessages(IEnumerable&lt;int&gt;, string, bool) {#movemessages_15}

移动消息

```csharp
public void MoveMessages(IEnumerable<int> sequenceSet, string folderName, bool commitDeletions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceSet | IEnumerable`1 | 邮件的序列号集合 |
| folderName | 字符串 | 要移动消息的文件夹名称 |
| commitDeletions | 布尔 | 指定是否应提交删除操作。 |

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## MoveMessages(IConnection, IEnumerable&lt;int&gt;, string) {#movemessages_4}

移动 messaeg

```csharp
public void MoveMessages(IConnection connection, IEnumerable<int> sequenceSet, string folderName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sequenceSet | IEnumerable`1 | 邮件的序列号集合 |
| folderName | 字符串 | 要移动消息的文件夹名称 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## MoveMessages(IEnumerable&lt;int&gt;, string) {#movemessages_14}

移动消息

```csharp
public void MoveMessages(IEnumerable<int> sequenceSet, string folderName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceSet | IEnumerable`1 | 邮件的序列号集合 |
| folderName | 字符串 | 要移动消息的文件夹名称 |

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## MoveMessages(IConnection, string, string, string, bool) {#movemessages_9}

移动消息

```csharp
public void MoveMessages(IConnection connection, string startUid, string endUid, string folderName, 
    bool commitDeletions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| startUid | 字符串 | 邮件列表的起始 UID |
| endUid | 字符串 | 邮件列表的结束 UID |
| folderName | 字符串 | 要移动消息的文件夹名称 |
| commitDeletions | 布尔 | 指定是否应提交删除操作。 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## MoveMessages(string, string, string, bool) {#movemessages_19}

移动消息

```csharp
public void MoveMessages(string startUid, string endUid, string folderName, bool commitDeletions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startUid | 字符串 | 邮件列表的起始 UID |
| endUid | 字符串 | 邮件列表的结束 UID |
| folderName | 字符串 | 要移动消息的文件夹名称 |
| commitDeletions | 布尔 | 指定是否应提交删除操作。 |

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## MoveMessages(IConnection, string, string, string) {#movemessages_8}

移动消息

```csharp
public void MoveMessages(IConnection connection, string startUid, string endUid, string folderName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| startUid | 字符串 | 邮件列表的起始 UID |
| endUid | 字符串 | 邮件列表的结束 UID |
| folderName | 字符串 | 要移动消息的文件夹名称 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## MoveMessages(string, string, string) {#movemessages_18}

移动消息

```csharp
public void MoveMessages(string startUid, string endUid, string folderName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startUid | 字符串 | 邮件列表的起始 UID |
| endUid | 字符串 | 邮件列表的结束 UID |
| folderName | 字符串 | 要移动消息的文件夹名称 |

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## MoveMessages(IConnection, IEnumerable&lt;string&gt;, string, bool) {#movemessages_7}

移动消息

```csharp
public void MoveMessages(IConnection connection, IEnumerable<string> uidSet, string folderName, 
    bool commitDeletions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| uidSet | IEnumerable`1 | 邮件的 UID 集合 |
| folderName | 字符串 | 要移动消息的文件夹名称 |
| commitDeletions | 布尔 | 指定是否应提交删除操作。 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


