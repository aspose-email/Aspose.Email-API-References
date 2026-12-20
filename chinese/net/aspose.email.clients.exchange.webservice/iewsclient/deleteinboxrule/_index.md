---
title: "IEWSClient.DeleteInboxRule"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。删除指定的收件箱规则"
type: docs
weight: 630
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/deleteinboxrule/
---
## DeleteInboxRule(string) {#deleteinboxrule}

删除指定的收件箱规则

```csharp
public void DeleteInboxRule(string ruleId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| ruleId | 字符串 | 要删除的收件箱规则的 ID |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | 当 *ruleId* 为 `null` 或 `empty` 时抛出 |

### 另请参见

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteInboxRule(string, string) {#deleteinboxrule_1}

删除指定的收件箱规则

```csharp
public void DeleteInboxRule(string ruleId, string mailbox)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| ruleId | 字符串 | 要删除的收件箱规则的 ID |
| mailbox | 字符串 | 规则所在的邮箱。注意：如果将其设置为 `null` 或 `empty`，则将在默认邮箱中搜索规则 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | 当 *ruleId* 为 `null` 或 `empty` 时抛出 |

### 另请参见

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


