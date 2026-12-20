---
title: "IGmailClientAsync.ListAccessRulesAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGmailClientAsync 方法。异步检索日历的所有访问控制规则"
type: docs
weight: 340
url: /zh/net/aspose.email.clients.google/igmailclientasync/listaccessrulesasync/
---
## IGmailClientAsync.ListAccessRulesAsync method

异步检索日历的所有访问控制规则。

```csharp
public Task<AccessControlRule[]> ListAccessRulesAsync(string calendarId, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | 字符串 | 日历的 ID。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含一个 [`AccessControlRule`](../../accesscontrolrule/) 数组。

### 另请参见

* class [AccessControlRule](../../accesscontrolrule/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


