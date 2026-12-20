---
title: "IGraphClient.ListOverrides"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClient 方法。获取用户设置的覆盖规则，这些规则始终以特定方式对来自特定发件人的消息进行分类。每个覆盖对应发件人的 SMTP 地址。最初用户没有任何覆盖。权限 调用此 API 需要以下权限之一。要了解更多包括如何选择权限，请参阅 Permissions。委派 工作或学校账户 Mail.Read 委派 个人 Microsoft 账户 Mail.Read 应用 程序 Mail.Read"
type: docs
weight: 480
url: /zh/net/aspose.email.clients.graph/igraphclient/listoverrides/
---
## IGraphClient.ListOverrides method

获取用户设置的覆盖规则，以始终以特定方式对来自某些发件人的邮件进行分类。每个覆盖规则对应发件人的 SMTP 地址。最初，用户没有任何覆盖规则。权限：调用此 API 需要以下权限之一。了解更多，包括如何选择权限，请参阅 Permissions。委派（工作或学校账户）Mail.Read 委派（个人 Microsoft 账户）Mail.Read 应用程序 Mail.Read

```csharp
public List<ClassificationOverride> ListOverrides(ODataQueryBuilder queryBuilder = null)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| queryBuilder | ODataQueryBuilder | 用于过滤覆盖的可选 OData 查询生成器。 |

### 另请参见

* class [ClassificationOverride](../../classificationoverride/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)


