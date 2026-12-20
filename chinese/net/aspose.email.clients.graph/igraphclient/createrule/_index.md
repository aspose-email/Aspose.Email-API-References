---
title: "IGraphClient.CreateRule"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClient 方法。通过指定一组条件和操作来创建邮件规则。Outlook 在用户收件箱中的来信符合指定条件时执行这些操作。权限：调用此 API 需要以下权限之一。欲了解更多信息，包括如何选择权限，请参阅 Permissions。Delegated work or school account MailboxSettings.ReadWrite Delegated personal Microsoft account MailboxSettings.ReadWrite Application MailboxSettings.ReadWrite"
type: docs
weight: 210
url: /zh/net/aspose.email.clients.graph/igraphclient/createrule/
---
## IGraphClient.CreateRule method

通过指定一组条件和操作来创建邮件规则。如果用户收件箱中的传入邮件满足指定条件，Outlook 将执行这些操作。权限：调用此 API 需要以下权限之一。了解更多，包括如何选择权限，请参阅 Permissions。Delegated（工作或学校账户）MailboxSettings.ReadWrite，Delegated（个人 Microsoft 账户）MailboxSettings.ReadWrite，Application MailboxSettings.ReadWrite

```csharp
public InboxRule CreateRule(InboxRule rule)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 规则 | InboxRule | 将在收件箱中创建的规则 |

### 返回值

已创建的规则

### 另请参见

* class [InboxRule](../../../aspose.email.clients.exchange/inboxrule/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)


