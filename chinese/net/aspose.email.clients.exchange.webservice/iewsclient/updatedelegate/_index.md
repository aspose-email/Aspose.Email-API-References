---
title: "IEWSClient.UpdateDelegate"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。更新在指定邮箱上被授予访问权限的委托用户设置"
type: docs
weight: 1460
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/updatedelegate/
---
## IEWSClient.UpdateDelegate method

更新被授予对指定邮箱访问权限的委托用户设置。

```csharp
public void UpdateDelegate(ExchangeDelegateUser delegateUser, string mailbox)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| delegateUser | ExchangeDelegateUser | 委托用户的新设置。 |
| mailbox | 字符串 | 委托用户被授予访问权限的邮箱。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *delegateUser* 为 `null`。 |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *mailbox* 为 `null` 或 `empty`。 |

### 另请参见

* class [ExchangeDelegateUser](../../exchangedelegateuser/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


