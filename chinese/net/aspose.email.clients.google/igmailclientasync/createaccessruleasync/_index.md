---
title: "IGmailClientAsync.CreateAccessRuleAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGmailClientAsync 方法。异步创建日历的访问控制规则"
type: docs
weight: 30
url: /zh/net/aspose.email.clients.google/igmailclientasync/createaccessruleasync/
---
## IGmailClientAsync.CreateAccessRuleAsync method

异步为日历创建访问控制规则。

```csharp
public Task<AccessControlRule> CreateAccessRuleAsync(string calendarId, AccessControlRule role, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | 字符串 | 日历的 ID。 |
| role | AccessControlRule | 要创建的访问控制规则。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已创建的 [`AccessControlRule`](../../accesscontrolrule/)。

### 另请参见

* class [AccessControlRule](../../accesscontrolrule/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


