---
title: "IEWSClient.ListMessagesByPage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。列出指定文件夹中的邮件"
type: docs
weight: 1150
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/listmessagesbypage/
---
## ListMessagesByPage(string, int) {#listmessagesbypage_4}

列出指定文件夹中的邮件。

```csharp
public ExchangeMessagePageInfo ListMessagesByPage(string folder, int itemsPerPage)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 用于搜索消息的文件夹。 |
| itemsPerPage | Int32 | 页面中的项目数量。 |

### 返回值

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### 另请参见

* class [ExchangeMessagePageInfo](../../../aspose.email.clients.exchange/exchangemessagepageinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPage(string, MailQuery, int) {#listmessagesbypage_2}

列出指定文件夹中的邮件。

```csharp
public ExchangeMessagePageInfo ListMessagesByPage(string folder, MailQuery query, int itemsPerPage)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 用于搜索消息的文件夹。 |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 表示搜索条件。 |
| itemsPerPage | Int32 | 页面中的项目数量。 |

### 返回值

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### 另请参见

* class [ExchangeMessagePageInfo](../../../aspose.email.clients.exchange/exchangemessagepageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPage(string, int, int) {#listmessagesbypage_5}

列出指定文件夹中的邮件。

```csharp
public ExchangeMessagePageInfo ListMessagesByPage(string folder, int itemsPerPage, int offset)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 用于搜索消息的文件夹。 |
| itemsPerPage | Int32 | 页面中的项目数量。 |
| 偏移量 | Int32 | 视图中下一页的偏移量 |

### 返回值

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### 另请参见

* class [ExchangeMessagePageInfo](../../../aspose.email.clients.exchange/exchangemessagepageinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPage(string, MailQuery, int, int) {#listmessagesbypage_3}

列出指定文件夹中的邮件。

```csharp
public ExchangeMessagePageInfo ListMessagesByPage(string folder, MailQuery query, int itemsPerPage, 
    int offset)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 用于搜索消息的文件夹。 |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 表示搜索条件。 |
| itemsPerPage | Int32 | 页面中的项目数量。 |
| 偏移量 | Int32 | 视图中下一页的偏移量 |

### 返回值

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### 另请参见

* class [ExchangeMessagePageInfo](../../../aspose.email.clients.exchange/exchangemessagepageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPage(string, int, int, ExchangeListMessagesOptions) {#listmessagesbypage_6}

列出指定文件夹中的邮件。

```csharp
public ExchangeMessagePageInfo ListMessagesByPage(string folder, int itemsPerPage, int pageOffset, 
    ExchangeListMessagesOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 用于搜索消息的文件夹。 |
| itemsPerPage | Int32 | 页面中的项目数量。 |
| pageOffset | Int32 | 视图中下一个项目的偏移量 |
| options | ExchangeListMessagesOptions | 指定列出的设置 |

### 返回值

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### 另请参见

* class [ExchangeMessagePageInfo](../../../aspose.email.clients.exchange/exchangemessagepageinfo/)
* enum [ExchangeListMessagesOptions](../../../aspose.email.clients.exchange/exchangelistmessagesoptions/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPage(string, PageInfo) {#listmessagesbypage}

列出指定文件夹中的邮件。

```csharp
public ExchangeMessagePageInfo ListMessagesByPage(string folder, PageInfo pageInfo)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 用于搜索消息的文件夹。 |
| pageInfo | PageInfo | 页面信息 |

### 返回值

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### 另请参见

* class [ExchangeMessagePageInfo](../../../aspose.email.clients.exchange/exchangemessagepageinfo/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPage(string, PageInfo, ExchangeListMessagesOptions) {#listmessagesbypage_1}

列出指定文件夹中的邮件。

```csharp
public ExchangeMessagePageInfo ListMessagesByPage(string folder, PageInfo pageInfo, 
    ExchangeListMessagesOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 用于搜索消息的文件夹。 |
| pageInfo | PageInfo | 页面信息 |
| options | ExchangeListMessagesOptions | 指定列出的设置 |

### 返回值

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### 另请参见

* class [ExchangeMessagePageInfo](../../../aspose.email.clients.exchange/exchangemessagepageinfo/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* enum [ExchangeListMessagesOptions](../../../aspose.email.clients.exchange/exchangelistmessagesoptions/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


