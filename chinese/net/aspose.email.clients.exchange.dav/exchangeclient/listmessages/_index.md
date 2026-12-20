---
title: "ExchangeClient.ListMessages"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ExchangeClient 方法。列出消息"
type: docs
weight: 280
url: /zh/net/aspose.email.clients.exchange.dav/exchangeclient/listmessages/
---
## ListMessages(string) {#listmessages}

列出消息。

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 该文件夹。 |

### 返回值

一个 [`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)

### 另请参见

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, int) {#listmessages_4}

列出消息。

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder, int maxNumberOfMessages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 该文件夹。 |
| maxNumberOfMessages | Int32 | 最大消息数 |

### 返回值

一个 [`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)

### 另请参见

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, string, bool) {#listmessages_7}

列出消息。

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder, string messageClass, 
    bool recursive)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 该文件夹。 |
| messageClass | 字符串 | 消息类。 |
| 递归 | 布尔 | 如果设置为 `true` [recursive]。 |

### 另请参见

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, bool) {#listmessages_3}

列出指定文件夹中的消息

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder, bool recursive)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 文件夹的 Uri |
| 递归 | 布尔 | 指示是否进行递归列出。 |

### 返回值

消息信息的集合

### 另请参见

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, string) {#listmessages_6}

列出消息。

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder, string query)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 该文件夹。 |
| 查询 | 字符串 | 查询。 |

### 另请参见

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, MailQuery, bool) {#listmessages_2}

列出消息。

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder, MailQuery query, bool recursive)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 包含消息的文件夹的 Uri。 |
| query | MailQuery | 表示搜索条件的 [`MailQuery`](../../../aspose.email.tools.search/mailquery/)。 |
| 递归 | 布尔 | 指示是否进行递归列出。 |

### 返回值

消息信息集合。

### 另请参见

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, ExchangeListMessagesOptions) {#listmessages_1}

列出指定文件夹中的邮件。

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder, 
    ExchangeListMessagesOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 文件夹 url |
| options | ExchangeListMessagesOptions | 指定列出的设置 |

### 返回值

一个[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)集合。

### 另请参见

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* enum [ExchangeListMessagesOptions](../../../aspose.email.clients.exchange/exchangelistmessagesoptions/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, int, ExchangeListMessagesOptions) {#listmessages_5}

列出指定文件夹中的消息

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder, int maxNumberOfMessages, 
    ExchangeListMessagesOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 文件夹的 Uri |
| maxNumberOfMessages | Int32 | 最大消息数 |
| options | ExchangeListMessagesOptions | 指定列出的设置 |

### 返回值

消息信息的集合

### 另请参见

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* enum [ExchangeListMessagesOptions](../../../aspose.email.clients.exchange/exchangelistmessagesoptions/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


