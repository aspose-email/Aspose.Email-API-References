---
title: "Pop3Client.ListMessages"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Pop3Client 方法。列出消息。获取每条消息的信息"
type: docs
weight: 290
url: /zh/net/aspose.email.clients.pop3/pop3client/listmessages/
---
## ListMessages(IEnumerable&lt;string&gt;) {#listmessages_13}

列出消息。获取每条消息的信息

```csharp
public Pop3MessageInfoCollection ListMessages(IEnumerable<string> uniqueIdLst)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueIdLst | IEnumerable`1 | 用于从服务器检索的 [`Pop3MessageInfo`](../../pop3messageinfo/) 的 UniqueId 列表 |

### 返回值

Pop3MessageInfoCollection

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IEnumerable&lt;int&gt;) {#listmessages_12}

列出消息。获取每条消息的信息

```csharp
public Pop3MessageInfoCollection ListMessages(IEnumerable<int> sequenceNumberLst)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumberLst | IEnumerable`1 | 用于从服务器检索的 [`Pop3MessageInfo`](../../pop3messageinfo/) 的 sequenceNumber 列表 |

### 返回值

Pop3MessageInfoCollection

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, IEnumerable&lt;string&gt;) {#listmessages_7}

列出消息。获取每条消息的信息

```csharp
public Pop3MessageInfoCollection ListMessages(IConnection connection, 
    IEnumerable<string> uniqueIdLst)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| uniqueIdLst | IEnumerable`1 | 用于从服务器检索的 [`Pop3MessageInfo`](../../pop3messageinfo/) 的 UniqueId 列表 |

### 返回值

Pop3MessageInfoCollection

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, IEnumerable&lt;int&gt;) {#listmessages_6}

列出消息。获取每条消息的信息

```csharp
public Pop3MessageInfoCollection ListMessages(IConnection connection, 
    IEnumerable<int> sequenceNumberLst)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sequenceNumberLst | IEnumerable`1 | 用于从服务器检索的 [`Pop3MessageInfo`](../../pop3messageinfo/) 的 sequenceNumber 列表 |

### 返回值

Pop3MessageInfoCollection

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection) {#listmessages_1}

列出消息。获取每条消息的信息

```csharp
public Pop3MessageInfoCollection ListMessages(IConnection connection)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |

### 返回值

Pop3MessageInfoCollection

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, bool) {#listmessages_5}

列出消息。获取每条消息的信息

```csharp
public Pop3MessageInfoCollection ListMessages(IConnection connection, bool closeTransaction)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| closeTransaction | 布尔 | 指示在检索列表之前是否必须关闭当前事务。 |

### 返回值

Pop3MessageInfoCollection

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, MailQuery) {#listmessages_4}

列出消息。

```csharp
public Pop3MessageInfoCollection ListMessages(IConnection connection, MailQuery query)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 对象。 |

### 返回值

Pop3MessageInfo 对象的集合。

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, Pop3ListFields) {#listmessages_2}

列出消息。

```csharp
public Pop3MessageInfoCollection ListMessages(IConnection connection, Pop3ListFields fields)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 字段 | Pop3ListFields | 我们想获取的字段 |

### 返回值

Pop3MessageInfoCollection

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, Pop3ListFields, bool, MailQuery) {#listmessages_3}

列出消息。

```csharp
public Pop3MessageInfoCollection ListMessages(IConnection connection, Pop3ListFields fields, 
    bool closeTransaction, MailQuery query)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 字段 | Pop3ListFields | 我们想获取的字段 |
| closeTransaction | 布尔 | 指示在检索列表之前是否必须关闭当前事务。 |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 对象。 |

### 返回值

Pop3MessageInfoCollection

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages() {#listmessages}

列出消息。获取每条消息的信息

```csharp
public Pop3MessageInfoCollection ListMessages()
```

### 返回值

Pop3MessageInfoCollection

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(bool) {#listmessages_11}

列出消息。获取每条消息的信息

```csharp
public Pop3MessageInfoCollection ListMessages(bool closeTransaction)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| closeTransaction | 布尔 | 指示在检索列表之前是否必须关闭当前事务。 |

### 返回值

Pop3MessageInfoCollection

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(MailQuery) {#listmessages_10}

列出消息。

```csharp
public Pop3MessageInfoCollection ListMessages(MailQuery query)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 对象。 |

### 返回值

Pop3MessageInfo 对象的集合。

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(Pop3ListFields) {#listmessages_8}

列出消息。

```csharp
public Pop3MessageInfoCollection ListMessages(Pop3ListFields fields)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 字段 | Pop3ListFields | 我们想获取的字段 |

### 返回值

Pop3MessageInfoCollection

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(Pop3ListFields, bool, MailQuery) {#listmessages_9}

列出消息。

```csharp
public Pop3MessageInfoCollection ListMessages(Pop3ListFields fields, bool closeTransaction, 
    MailQuery query)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 字段 | Pop3ListFields | 我们想获取的字段 |
| closeTransaction | 布尔 | 指示在检索列表之前是否必须关闭当前事务。 |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 对象。 |

### 返回值

Pop3MessageInfoCollection

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)


