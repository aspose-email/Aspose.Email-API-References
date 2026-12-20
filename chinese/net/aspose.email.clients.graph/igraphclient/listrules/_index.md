---
title: "IGraphClient.ListRules"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClient 方法。获取用户收件箱中定义的所有 messageRule 对象。权限：调用此 API 需要以下权限之一。欲了解更多信息，包括如何选择权限，请参阅 Permissions。 Delegated work or school account MailboxSettings.Read Delegated personal Microsoft account MailboxSettings.Read Application MailboxSettings.Read"
type: docs
weight: 490
url: /zh/net/aspose.email.clients.graph/igraphclient/listrules/
---
## IGraphClient.ListRules method

获取为用户收件箱定义的所有 messageRule 对象。权限：调用此 API 需要以下权限之一。了解更多，包括如何选择权限，请参阅 Permissions。委派（工作或学校账户）MailboxSettings.Read 委派（个人 Microsoft 账户）MailboxSettings.Read 应用程序 MailboxSettings.Read

```csharp
public List<InboxRule> ListRules(ODataQueryBuilder queryBuilder = null)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| queryBuilder | ODataQueryBuilder | 用于过滤规则的可选 OData 查询生成器。 |

### 返回值

收件箱规则列表

### 另请参见

* class [InboxRule](../../../aspose.email.clients.exchange/inboxrule/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)


