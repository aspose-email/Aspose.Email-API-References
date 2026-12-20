---
title: "Pop3Client.ListMessagesAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Pop3Client 方法。列出消息。获取每条消息的信息"
type: docs
weight: 300
url: /zh/net/aspose.email.clients.pop3/pop3client/listmessagesasync/
---
## ListMessagesAsync(IConnection) {#listmessagesasync_1}

列出消息。获取每条消息的信息

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(IConnection connection)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |

### 返回值

任务对象，带有此操作的委托

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, bool) {#listmessagesasync_8}

列出消息。获取每条消息的信息

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(IConnection connection, 
    bool closeTransaction)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| closeTransaction | 布尔 | 指示在检索列表之前是否必须关闭当前事务。 |

### 返回值

任务对象，带有此操作的委托

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, MailQuery) {#listmessagesasync_6}

列出消息。

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(IConnection connection, MailQuery query)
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

## ListMessagesAsync(IConnection, Pop3ListFields) {#listmessagesasync_2}

列出消息。

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(IConnection connection, 
    Pop3ListFields fields)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 字段 | Pop3ListFields | 我们想获取的字段 |

### 返回值

任务对象，带有此操作的委托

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

## ListMessagesAsync(IConnection, Pop3ListFields, bool, MailQuery) {#listmessagesasync_3}

列出消息。

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(IConnection connection, 
    Pop3ListFields fields, bool closeTransaction, MailQuery query)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 字段 | Pop3ListFields | 我们想获取的字段 |
| closeTransaction | 布尔 | 指示在检索列表之前是否必须关闭当前事务。 |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 对象。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync() {#listmessagesasync}

列出消息。获取每条消息的信息

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync()
```

### 返回值

任务对象，带有此操作的委托

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(bool) {#listmessagesasync_17}

列出消息。获取每条消息的信息

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(bool closeTransaction)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| closeTransaction | 布尔 | 指示在检索列表之前是否必须关闭当前事务。 |

### 返回值

任务对象，带有此操作的委托

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(MailQuery) {#listmessagesasync_15}

列出消息。

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(MailQuery query)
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

## ListMessagesAsync(Pop3ListFields) {#listmessagesasync_11}

列出消息。

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(Pop3ListFields fields)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 字段 | Pop3ListFields | 我们想获取的字段 |

### 返回值

任务对象，带有此操作的委托

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(Pop3ListFields, bool, MailQuery) {#listmessagesasync_12}

列出消息。

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(Pop3ListFields fields, 
    bool closeTransaction, MailQuery query)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 字段 | Pop3ListFields | 我们想获取的字段 |
| closeTransaction | 布尔 | 指示在检索列表之前是否必须关闭当前事务。 |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 对象。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, CancellationToken) {#listmessagesasync_10}

列出消息。获取每条消息的信息

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(IConnection connection, 
    CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, bool, CancellationToken) {#listmessagesasync_9}

列出消息。获取每条消息的信息

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(IConnection connection, 
    bool closeTransaction, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| closeTransaction | 布尔 | 指示在检索列表之前是否必须关闭当前事务。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, MailQuery, CancellationToken) {#listmessagesasync_7}

列出消息。

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(IConnection connection, MailQuery query, 
    CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 对象。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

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

## ListMessagesAsync(IConnection, Pop3ListFields, CancellationToken) {#listmessagesasync_5}

列出消息。

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(IConnection connection, 
    Pop3ListFields fields, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 字段 | Pop3ListFields | 我们想获取的字段 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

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

## ListMessagesAsync(IConnection, Pop3ListFields, bool, MailQuery, CancellationToken) {#listmessagesasync_4}

列出消息。

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(IConnection connection, 
    Pop3ListFields fields, bool closeTransaction, MailQuery query, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 字段 | Pop3ListFields | 我们想获取的字段 |
| closeTransaction | 布尔 | 指示在检索列表之前是否必须关闭当前事务。 |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 对象。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(CancellationToken) {#listmessagesasync_19}

列出消息。获取每条消息的信息

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(bool, CancellationToken) {#listmessagesasync_18}

列出消息。获取每条消息的信息

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(bool closeTransaction, 
    CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| closeTransaction | 布尔 | 指示在检索列表之前是否必须关闭当前事务。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(MailQuery, CancellationToken) {#listmessagesasync_16}

列出消息。

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(MailQuery query, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 对象。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

Pop3MessageInfo 对象的集合。

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(Pop3ListFields, CancellationToken) {#listmessagesasync_14}

列出消息。

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(Pop3ListFields fields, 
    CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 字段 | Pop3ListFields | 我们想获取的字段 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

## 备注

请注意，已标记为删除的消息不会被列出

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(Pop3ListFields, bool, MailQuery, CancellationToken) {#listmessagesasync_13}

列出消息。

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(Pop3ListFields fields, 
    bool closeTransaction, MailQuery query, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 字段 | Pop3ListFields | 我们想获取的字段 |
| closeTransaction | 布尔 | 指示在检索列表之前是否必须关闭当前事务。 |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 对象。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)


