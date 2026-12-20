---
title: "IEWSClient.CreateInboxRule"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。创建指定的收件箱规则"
type: docs
weight: 510
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/createinboxrule/
---
## CreateInboxRule(InboxRule) {#createinboxrule}

创建指定的收件箱规则。

```csharp
public void CreateInboxRule(InboxRule rule)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 规则 | InboxRule | 要创建的收件箱规则 |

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

## CreateInboxRule(InboxRule, string) {#createinboxrule_1}

创建指定的收件箱规则。

```csharp
public void CreateInboxRule(InboxRule rule, string mailbox)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 规则 | InboxRule | 要创建的收件箱规则 |
| mailbox | 字符串 | 用于创建规则的邮箱。注意：如果设置为 `null` 或 `empty`，规则将创建在默认邮箱中 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | 当 *rule* 为 `null` 时抛出 |

### 另请参见

* class [InboxRule](../../../aspose.email.clients.exchange/inboxrule/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


