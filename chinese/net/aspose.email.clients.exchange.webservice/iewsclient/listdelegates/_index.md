---
title: "IEWSClient.ListDelegates"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。列出在指定邮箱上被授予访问权限的用户"
type: docs
weight: 1100
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/listdelegates/
---
## IEWSClient.ListDelegates method

列出在指定邮箱上被授予访问权限的用户。

```csharp
public ExchangeDelegateUserCollection ListDelegates(string mailbox)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailbox | 字符串 | 一个邮箱。 |

### 返回值

一个表示委托用户的[`ExchangeDelegateUserCollection`](../../exchangedelegateusercollection/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *mailbox* 为 `null` 或 `empty`。 |

### 另请参见

* class [ExchangeDelegateUserCollection](../../exchangedelegateusercollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


