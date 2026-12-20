---
title: "ImapClient.ListMessages"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ImapClient 方法。列出消息。获取每条消息的信息"
type: docs
weight: 880
url: /zh/net/aspose.email.clients.imap/imapclient/listmessages/
---
## ListMessages(string, ImapListFields, int) {#listmessages_21}

列出消息。获取每条消息的信息

```csharp
public ImapMessageInfoCollection ListMessages(string folderName, ImapListFields fieldsList, 
    int maxNumberOfMessages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderName | 字符串 | 用于检索消息的文件夹。 |
| fieldsList | ImapListFields | 可以从服务器检索的字段。 |
| maxNumberOfMessages | Int32 | 最大消息数量。 |

### 返回值

ImapMessageInfoCollection

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* enum [ImapListFields](../../imaplistfields/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, string, ImapListFields, int) {#listmessages_8}

列出消息。获取每条消息的信息

```csharp
public ImapMessageInfoCollection ListMessages(IConnection connection, string folderName, 
    ImapListFields fieldsList, int maxNumberOfMessages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| folderName | 字符串 | 用于检索消息的文件夹。 |
| fieldsList | ImapListFields | 可以从服务器检索的字段。 |
| maxNumberOfMessages | Int32 | 最大消息数量。 |

### 返回值

ImapMessageInfoCollection

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* enum [ImapListFields](../../imaplistfields/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, IEnumerable&lt;string&gt;) {#listmessages_26}

列出消息。获取每条消息的信息

```csharp
public ImapMessageInfoCollection ListMessages(string folderName, IEnumerable<string> uniqueIdLst)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderName | 字符串 | 用于检索消息的文件夹。 |
| uniqueIdLst | IEnumerable`1 | 用于从服务器检索的 [`ImapMessageInfo`](../../imapmessageinfo/) 的 UniqueId 列表。 |

### 返回值

ImapMessageInfoCollection

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, IEnumerable&lt;int&gt;) {#listmessages_25}

列出消息。获取每条消息的信息

```csharp
public ImapMessageInfoCollection ListMessages(string folderName, IEnumerable<int> sequenceNumberLst)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderName | 字符串 | 用于检索消息的文件夹。 |
| sequenceNumberLst | IEnumerable`1 | 用于从服务器检索的 [`ImapMessageInfo`](../../imapmessageinfo/) 的 sequenceNumber 列表。 |

### 返回值

ImapMessageInfoCollection

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, string, IEnumerable&lt;string&gt;) {#listmessages_13}

列出消息。获取每条消息的信息

```csharp
public ImapMessageInfoCollection ListMessages(IConnection connection, string folderName, 
    IEnumerable<string> uniqueIdLst)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| folderName | 字符串 | 用于检索消息的文件夹。 |
| uniqueIdLst | IEnumerable`1 | 用于从服务器检索的 [`ImapMessageInfo`](../../imapmessageinfo/) 的 UniqueId 列表。 |

### 返回值

ImapMessageInfoCollection

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, string, IEnumerable&lt;int&gt;) {#listmessages_12}

列出消息。获取每条消息的信息

```csharp
public ImapMessageInfoCollection ListMessages(IConnection connection, string folderName, 
    IEnumerable<int> sequenceNumberLst)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| folderName | 字符串 | 用于检索消息的文件夹。 |
| sequenceNumberLst | IEnumerable`1 | 用于从服务器检索的 [`ImapMessageInfo`](../../imapmessageinfo/) 的 sequenceNumber 列表。 |

### 返回值

ImapMessageInfoCollection

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, string, long, bool, IEnumerable&lt;string&gt;) {#listmessages_11}

获取指定文件夹中的消息列表

```csharp
public ImapMessageInfoCollection ListMessages(IConnection connection, string folderName, 
    long modificationSequence, bool retrieveRecursively, IEnumerable<string> messageExtraFields)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| folderName | 字符串 | 用于检索消息的文件夹。 |
| modificationSequence | Int64 | 修改序列 |
| retrieveRecursively | 布尔 | 指示是否需要递归检索消息。 |
| messageExtraFields | IEnumerable`1 | 将请求的消息的额外参数列表。 |

### 返回值

ImapMessageInfo 对象的集合

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection) {#listmessages_1}

获取当前文件夹中的消息列表

```csharp
public ImapMessageInfoCollection ListMessages(IConnection connection)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |

### 返回值

ImapMessageInfo 对象的集合

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, string) {#listmessages_7}

获取指定文件夹中的消息列表

```csharp
public ImapMessageInfoCollection ListMessages(IConnection connection, string folderName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| folderName | 字符串 | 用于检索消息的文件夹。 |

### 返回值

ImapMessageInfo 对象的集合

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, bool) {#listmessages_4}

获取当前文件夹中的消息列表

```csharp
public ImapMessageInfoCollection ListMessages(IConnection connection, bool retrieveRecursively)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| retrieveRecursively | 布尔 | 指示是否需要递归检索消息。 |

### 返回值

ImapMessageInfo 对象的集合

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, long) {#listmessages_6}

获取当前文件夹中修改序列大于指定值的消息列表。更多信息请参见 https://tools.ietf.org/html/rfc7162

```csharp
public ImapMessageInfoCollection ListMessages(IConnection connection, long modificationSequence)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| modificationSequence | Int64 | 修改序列 |

### 返回值

表示消息信息的 [`ImapMessageInfo`](../../imapmessageinfo/) 集合。

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, string, bool) {#listmessages_10}

获取指定文件夹中的消息列表

```csharp
public ImapMessageInfoCollection ListMessages(IConnection connection, string folderName, 
    bool retrieveRecursively)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| folderName | 字符串 | 用于检索消息的文件夹。 |
| retrieveRecursively | 布尔 | 指示是否需要递归检索消息。 |

### 返回值

ImapMessageInfo 对象的集合

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages() {#listmessages}

获取当前文件夹中的消息列表

```csharp
public ImapMessageInfoCollection ListMessages()
```

### 返回值

ImapMessageInfo 对象的集合

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IEnumerable&lt;string&gt;) {#listmessages_19}

获取当前文件夹中的消息列表

```csharp
public ImapMessageInfoCollection ListMessages(IEnumerable<string> messageExtraFields)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageExtraFields | IEnumerable`1 | 将请求的消息的额外参数列表。 |

### 返回值

ImapMessageInfo 对象的集合

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(bool) {#listmessages_16}

获取当前文件夹中的消息列表

```csharp
public ImapMessageInfoCollection ListMessages(bool retrieveRecursively)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| retrieveRecursively | 布尔 | 指示是否需要递归检索消息。 |

### 返回值

ImapMessageInfo 对象的集合

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string) {#listmessages_20}

获取指定文件夹中的消息列表

```csharp
public ImapMessageInfoCollection ListMessages(string folderName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderName | 字符串 | 用于检索消息的文件夹。 |

### 返回值

ImapMessageInfo 对象的集合

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, bool) {#listmessages_23}

获取指定文件夹中的消息列表

```csharp
public ImapMessageInfoCollection ListMessages(string folderName, bool retrieveRecursively)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderName | 字符串 | 用于检索消息的文件夹。 |
| retrieveRecursively | 布尔 | 指示是否需要递归检索消息。 |

### 返回值

ImapMessageInfo 对象的集合

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, bool, IEnumerable&lt;string&gt;) {#listmessages_24}

获取指定文件夹中的消息列表

```csharp
public ImapMessageInfoCollection ListMessages(string folderName, bool retrieveRecursively, 
    IEnumerable<string> messageExtraFields)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderName | 字符串 | 用于检索消息的文件夹。 |
| retrieveRecursively | 布尔 | 指示是否需要递归检索消息。 |
| messageExtraFields | IEnumerable`1 | 将请求的消息的额外参数列表。 |

### 返回值

ImapMessageInfo 对象的集合

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(long) {#listmessages_18}

获取当前文件夹中修改序列大于指定值的消息列表。更多信息请参见 https://tools.ietf.org/html/rfc7162

```csharp
public ImapMessageInfoCollection ListMessages(long modificationSequence)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| modificationSequence | Int64 | 修改序列 |

### 返回值

表示消息信息的 [`ImapMessageInfo`](../../imapmessageinfo/) 集合。

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, string, MailQuery, int) {#listmessages_9}

获取当前文件夹中的消息列表。

```csharp
public ImapMessageInfoCollection ListMessages(IConnection connection, string folderName, 
    MailQuery query, int maxNumberOfMessages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| folderName | 字符串 | 消息位置 |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 表示搜索查询。 |
| maxNumberOfMessages | Int32 | 最大消息数量。 |

### 返回值

ImapMessageInfo 对象的集合。

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, MailQuery) {#listmessages_2}

获取当前文件夹中的消息列表。

```csharp
public ImapMessageInfoCollection ListMessages(IConnection connection, MailQuery query)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 表示搜索查询。 |

### 返回值

ImapMessageInfo 对象的集合。

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, MailQuery, int) {#listmessages_3}

获取当前文件夹中的消息列表。

```csharp
public ImapMessageInfoCollection ListMessages(IConnection connection, MailQuery query, 
    int maxNumberOfMessages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 表示搜索查询。 |
| maxNumberOfMessages | Int32 | 最大消息数量。 |

### 返回值

ImapMessageInfo 对象的集合。

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(MailQuery) {#listmessages_14}

获取当前文件夹中的消息列表。

```csharp
public ImapMessageInfoCollection ListMessages(MailQuery query)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 表示搜索查询。 |

### 返回值

ImapMessageInfo 对象的集合。

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, MailQuery, int) {#listmessages_22}

获取当前文件夹中的消息列表。

```csharp
public ImapMessageInfoCollection ListMessages(string folderName, MailQuery query, 
    int maxNumberOfMessages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderName | 字符串 | 消息位置 |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 表示搜索查询。 |
| maxNumberOfMessages | Int32 | 最大消息数量。 |

### 返回值

ImapMessageInfo 对象的集合。

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(MailQuery, int) {#listmessages_15}

获取当前文件夹中的消息列表。

```csharp
public ImapMessageInfoCollection ListMessages(MailQuery query, int maxNumberOfMessages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 表示搜索查询。 |
| maxNumberOfMessages | Int32 | 最大消息数量。 |

### 返回值

ImapMessageInfo 对象的集合。

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, int) {#listmessages_5}

获取当前文件夹中的消息列表。

```csharp
public ImapMessageInfoCollection ListMessages(IConnection connection, int maxNumberOfMessages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| maxNumberOfMessages | Int32 | 最大消息数量。 |

### 返回值

表示消息信息的 [`ImapMessageInfo`](../../imapmessageinfo/) 集合。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | *maxNumberOfMessages* 为负数。 |

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(int) {#listmessages_17}

获取当前文件夹中的消息列表。

```csharp
public ImapMessageInfoCollection ListMessages(int maxNumberOfMessages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| maxNumberOfMessages | Int32 | 最大消息数量。 |

### 返回值

表示消息信息的 [`ImapMessageInfo`](../../imapmessageinfo/) 集合。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | *maxNumberOfMessages* 为负数。 |

### 另请参见

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


