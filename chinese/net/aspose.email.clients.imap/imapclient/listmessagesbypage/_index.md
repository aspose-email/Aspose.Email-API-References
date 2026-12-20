---
title: "ImapClient.ListMessagesByPage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ImapClient 方法。获取消息列表"
type: docs
weight: 900
url: /zh/net/aspose.email.clients.imap/imapclient/listmessagesbypage/
---
## ListMessagesByPage(int, PageSettings) {#listmessagesbypage_2}

获取消息列表

```csharp
public ImapPageInfo ListMessagesByPage(int itemsPerPage, PageSettings settings)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemsPerPage | Int32 | 页面中的项目数量。 |
| settings | PageSettings | 设置。 |

### 返回值

表示异步操作状态的 IAsyncResult。

### 另请参见

* class [ImapPageInfo](../../imappageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPage(int, int, PageSettings) {#listmessagesbypage_3}

获取消息列表

```csharp
public ImapPageInfo ListMessagesByPage(int itemsPerPage, int pageOffset, PageSettings settings)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemsPerPage | Int32 | 页面中的项目数量。 |
| pageOffset | Int32 | 视图中下一页的偏移量 |
| settings | PageSettings | 设置。 |

### 返回值

表示异步操作状态的 IAsyncResult。

### 另请参见

* class [ImapPageInfo](../../imappageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPage(PageInfo, PageSettings) {#listmessagesbypage}

获取消息列表

```csharp
public ImapPageInfo ListMessagesByPage(PageInfo pageInfo, PageSettings settings)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| pageInfo | PageInfo | 要检索的下一页。 |
| settings | PageSettings | 设置。 |

### 返回值

表示异步操作状态的 IAsyncResult。

### 另请参见

* class [ImapPageInfo](../../imappageinfo/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPage(MailQuery, PageInfo, PageSettings) {#listmessagesbypage_1}

获取消息列表

```csharp
public ImapPageInfo ListMessagesByPage(MailQuery query, PageInfo pageInfo, PageSettings settings)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 表示搜索查询。 |
| pageInfo | PageInfo | 要检索的下一页。 |
| settings | PageSettings | 设置。 |

### 返回值

表示异步操作状态的 IAsyncResult。

### 另请参见

* class [ImapPageInfo](../../imappageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


