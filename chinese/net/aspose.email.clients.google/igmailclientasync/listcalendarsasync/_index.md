---
title: "IGmailClientAsync.ListCalendarsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGmailClientAsync 方法。异步检索用户的日历列表"
type: docs
weight: 370
url: /zh/net/aspose.email.clients.google/igmailclientasync/listcalendarsasync/
---
## ListCalendarsAsync(CancellationToken) {#listcalendarsasync_1}

异步检索用户的日历列表。

```csharp
public Task<ExtendedCalendar[]> ListCalendarsAsync(CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含一个 [`ExtendedCalendar`](../../extendedcalendar/) 数组。

### 另请参见

* class [ExtendedCalendar](../../extendedcalendar/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)

---

## ListCalendarsAsync(AccessRole, bool, CancellationToken) {#listcalendarsasync}

异步检索用户的日历列表。

```csharp
public Task<ExtendedCalendar[]> ListCalendarsAsync(AccessRole minAccessRole, bool showHidden, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| minAccessRole | AccessRole | 所需的最小访问角色。 |
| showHidden | 布尔 | 是否包含隐藏的日历。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含一个 [`ExtendedCalendar`](../../extendedcalendar/) 数组。

### 另请参见

* class [ExtendedCalendar](../../extendedcalendar/)
* enum [AccessRole](../../accessrole/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


