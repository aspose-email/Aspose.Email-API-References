---
title: "IEWSClient.UpdateInboxRule"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。更新指定的收件箱规则"
type: docs
weight: 1480
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/updateinboxrule/
---
## UpdateInboxRule(InboxRule) {#updateinboxrule}

更新指定的收件箱规则

```csharp
public void UpdateInboxRule(InboxRule rule)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 规则 | InboxRule | 一个要更新的收件箱规则 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | 当 *rule* 为 `null` 时抛出 |

### 另请参见

* class [InboxRule](../../../aspose.email.clients.exchange/inboxrule/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## UpdateInboxRule(InboxRule, string) {#updateinboxrule_1}

更新指定的收件箱规则

```csharp
public void UpdateInboxRule(InboxRule rule, string mailbox)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 规则 | InboxRule | 一个要更新的收件箱规则 |
| mailbox | 字符串 | 规则所在的邮箱。注意：如果将其设置为 `null` 或 `empty`，则将在默认邮箱中搜索规则 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | 当 *rule* 为 `null` 时抛出 |

### 另请参见

* class [InboxRule](../../../aspose.email.clients.exchange/inboxrule/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


