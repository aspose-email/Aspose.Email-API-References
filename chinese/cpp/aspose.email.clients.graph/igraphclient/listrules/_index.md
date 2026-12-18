---
title: "Aspose::Email::Clients::Graph::IGraphClient::ListRules 方法"
linktitle: "ListRules"
articleTitle: "ListRules"
second_title: "Aspose.Email for C++"
description: "获取为用户收件箱定义的所有 messageRule 对象。"
type: docs
weight: 480
url: /zh/cpp/aspose.email.clients.graph/igraphclient/listrules/
---

## ListRules {#listrules}

获取用户收件箱中定义的所有 messageRule 对象。权限 调用此 API 需要以下权限之一。了解更多，包括如何选择权限，请参阅 Permissions。委派（工作或学校账户） MailboxSettings.Read 委派（个人 Microsoft 账户） MailboxSettings.Read 应用 程序 MailboxSettings.Read

**Returns:** List of inbox rules

```cpp
ListRules(System::SharedPtr < ODataQueryBuilder > queryBuilder)
```

| 参数 | 描述 |
| --- | --- |
| queryBuilder | 用于过滤规则的可选 OData 查询构建器。 |

