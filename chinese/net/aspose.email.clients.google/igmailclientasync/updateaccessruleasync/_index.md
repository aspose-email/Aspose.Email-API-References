---
title: "IGmailClientAsync.UpdateAccessRuleAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGmailClientAsync 方法。异步更新日历的访问控制规则"
type: docs
weight: 420
url: /zh/net/aspose.email.clients.google/igmailclientasync/updateaccessruleasync/
---
## IGmailClientAsync.UpdateAccessRuleAsync method

异步更新日历的访问控制规则。

```csharp
public Task<AccessControlRule> UpdateAccessRuleAsync(string calendarId, AccessControlRule role, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | 字符串 | 日历的 ID。 |
| role | AccessControlRule | 要更新的访问控制规则。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已更新的 [`AccessControlRule`](../../accesscontrolrule/)。

### 另请参见

* class [AccessControlRule](../../accesscontrolrule/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


