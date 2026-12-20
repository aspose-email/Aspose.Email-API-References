---
title: "ImapClient.ListMessagesByPageAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ImapClient 方法。获取消息列表"
type: docs
weight: 910
url: /zh/net/aspose.email.clients.imap/imapclient/listmessagesbypageasync/
---
## ListMessagesByPageAsync(int, int, PageSettings) {#listmessagesbypageasync_2}

获取消息列表

```csharp
public Task<ImapPageInfo> ListMessagesByPageAsync(int itemsPerPage, int pageOffset, 
    PageSettings settings)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemsPerPage | Int32 | 页面中的项目数量。 |
| pageOffset | Int32 | 视图中下一页的偏移量 |
| settings | PageSettings | 设置。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [ImapPageInfo](../../imappageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPageAsync(MailQuery, PageInfo, PageSettings) {#listmessagesbypageasync}

获取消息列表

```csharp
public Task<ImapPageInfo> ListMessagesByPageAsync(MailQuery query, PageInfo pageInfo, 
    PageSettings settings)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 表示搜索查询。 |
| pageInfo | PageInfo | 要检索的下一页。 |
| settings | PageSettings | 设置。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [ImapPageInfo](../../imappageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPageAsync(int, int, PageSettings, CancellationToken) {#listmessagesbypageasync_3}

获取消息列表

```csharp
public Task<ImapPageInfo> ListMessagesByPageAsync(int itemsPerPage, int pageOffset, 
    PageSettings settings, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemsPerPage | Int32 | 页面中的项目数量。 |
| pageOffset | Int32 | 视图中下一页的偏移量 |
| settings | PageSettings | 设置。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [ImapPageInfo](../../imappageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPageAsync(MailQuery, PageInfo, PageSettings, CancellationToken) {#listmessagesbypageasync_1}

获取消息列表

```csharp
public Task<ImapPageInfo> ListMessagesByPageAsync(MailQuery query, PageInfo pageInfo, 
    PageSettings settings, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 表示搜索查询。 |
| pageInfo | PageInfo | 要检索的下一页。 |
| settings | PageSettings | 设置。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [ImapPageInfo](../../imappageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


