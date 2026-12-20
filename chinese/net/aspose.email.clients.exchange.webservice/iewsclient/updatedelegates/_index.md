---
title: "IEWSClient.UpdateDelegates"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。更新在指定邮箱上被授予访问权限的委托用户设置"
type: docs
weight: 1470
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/updatedelegates/
---
## IEWSClient.UpdateDelegates method

更新被授予对指定邮箱访问权限的委托用户设置。

```csharp
public void UpdateDelegates(ExchangeDelegateUserCollection delegateUsers, string mailbox)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| delegateUsers | ExchangeDelegateUserCollection | 一个包含委托新设置的 [`ExchangeDelegateUserCollection`](../../exchangedelegateusercollection/)。 |
| mailbox | 字符串 | 已授予委托用户访问权限的邮箱。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *delegateUsers* 为 `null`。 |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *mailbox* 为 `null` 或 `empty`。 |

### 另请参见

* class [ExchangeDelegateUserCollection](../../exchangedelegateusercollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


