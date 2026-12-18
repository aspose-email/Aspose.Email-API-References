---
title: "Aspose::Email::Clients::Graph::IGraphClient::ListOverrides 方法"
linktitle: "ListOverrides"
articleTitle: "ListOverrides"
second_title: "Aspose.Email for C++"
description: "获取用户设置的覆盖规则，这些规则始终以特定方式对来自特定发件人的邮件进行分类。"
type: docs
weight: 470
url: /zh/cpp/aspose.email.clients.graph/igraphclient/listoverrides/
---

## ListOverrides {#listoverrides}

获取用户设置的覆盖规则，以始终以特定方式对来自某些发件人的邮件进行分类。每个覆盖规则对应发件人的 SMTP 地址。最初，用户没有任何覆盖规则。权限：调用此 API 需要以下权限之一。了解更多，包括如何选择权限，请参阅 Permissions。委派（工作或学校账户） Mail.Read 委派（个人 Microsoft 账户） Mail.Read 应用 程序 Mail.Read

**Returns:** virtual System::SharedPtr <System::Collections::Generic::ListExt< System::SharedPtr < ClassificationOverride > > > Aspose::Email::Clients::Graph::

```cpp
ListOverrides(System::SharedPtr < ODataQueryBuilder > queryBuilder)
```

| 参数 | 描述 |
| --- | --- |
| queryBuilder | 用于过滤覆盖规则的可选 OData 查询构建器。 |

