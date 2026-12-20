---
title: "IGmailClientAsync.CreateCalendarAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGmailClientAsync 方法。异步创建日历"
type: docs
weight: 50
url: /zh/net/aspose.email.clients.google/igmailclientasync/createcalendarasync/
---
## CreateCalendarAsync(Calendar, CancellationToken) {#createcalendarasync}

异步创建日历。

```csharp
public Task<Calendar> CreateCalendarAsync(Calendar calendar, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 日历 | Calendar | 要创建的日历。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已创建的 [`Calendar`](../../calendar/)。

### 另请参见

* class [Calendar](../../calendar/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)

---

## CreateCalendarAsync(Calendar, bool, CancellationToken) {#createcalendarasync_1}

异步创建日历，并可选创建扩展日历。

```csharp
public Task<string> CreateCalendarAsync(Calendar calendar, bool useColorRgbFormat, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 日历 | Calendar | 要创建的日历。 |
| useColorRgbFormat | 布尔 | 是否对扩展日历使用 RGB 颜色格式。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已创建日历的 ID。

### 另请参见

* class [Calendar](../../calendar/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


