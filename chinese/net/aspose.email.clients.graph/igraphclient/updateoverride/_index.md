---
title: "IGraphClient.UpdateOverride"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClient 方法。 按指定方式更改覆盖项的 classifyAs 字段。 不能使用此方法更改 ClassificationOverride 实例中的其他任何字段。 如果发送者已有覆盖项且其显示名称发生更改，可使用 CreateOrUpdateOverride 强制更新现有覆盖项中的 name 字段。 如果发送者已有覆盖项且其 SMTP 地址发生更改，则只能删除现有覆盖项并使用新 SMTP 地址创建新覆盖项来更新该发送者的覆盖项。 权限 调用此 API 需要以下权限之一。 要了解更多包括如何选择权限，请参阅 Permissions。 Delegated 工作或学校账户 Mail.ReadWrite Delegated 个人 Microsoft 账户 Mail.ReadWrite Application Mail.ReadWrite"
type: docs
weight: 620
url: /zh/net/aspose.email.clients.graph/igraphclient/updateoverride/
---
## IGraphClient.UpdateOverride method

按指定方式更改覆盖规则的 classifyAs 字段。此方法不能更改 ClassificationOverride 实例中的其他字段。如果已存在某发件人的覆盖规则且该发件人更改了其显示名称，您可以使用 CreateOrUpdateOverride 强制更新现有覆盖规则中的 name 字段。如果已存在某发件人的覆盖规则且该发件人更改了其 SMTP 地址，删除现有覆盖规则并使用新 SMTP 地址创建新规则是唯一的“更新”该发件人覆盖规则的方法。权限：调用此 API 需要以下权限之一。了解更多，包括如何选择权限，请参阅 Permissions。委派（工作或学校账户）Mail.ReadWrite 委派（个人 Microsoft 账户）Mail.ReadWrite 应用程序 Mail.ReadWrite

```csharp
public ClassificationOverride UpdateOverride(ClassificationOverride classificationOverride)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| classificationOverride | ClassificationOverride | 要更新的 Classification override |

### 另请参见

* class [ClassificationOverride](../../classificationoverride/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)


