---
title: "IGmailClientAsync.FetchAccessRuleAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGmailClientAsync 方法。异步从日历中按 ID 获取访问控制规则"
type: docs
weight: 180
url: /zh/net/aspose.email.clients.google/igmailclientasync/fetchaccessruleasync/
---
## IGmailClientAsync.FetchAccessRuleAsync method

异步从日历中按 ID 获取访问控制规则。

```csharp
public Task<AccessControlRule> FetchAccessRuleAsync(string calendarId, string roleId, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | 字符串 | 日历的 ID。 |
| roleId | 字符串 | 访问控制规则的 ID。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已获取的 [`AccessControlRule`](../../accesscontrolrule/)。

### 另请参见

* class [AccessControlRule](../../accesscontrolrule/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


