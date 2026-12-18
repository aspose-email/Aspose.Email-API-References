---
title: "Aspose::Email::Clients::Graph::IGraphClient::CreateRule 方法"
linktitle: "CreateRule"
articleTitle: "CreateRule"
second_title: "Aspose.Email for C++"
description: "通过指定一组条件和操作来创建邮件规则。"
type: docs
weight: 120
url: /zh/cpp/aspose.email.clients.graph/igraphclient/createrule/
---

## CreateRule {#createrule}

通过指定一组条件和操作来创建邮件规则。如果用户收件箱中的来信满足指定条件，Outlook 将执行这些操作。权限：调用此 API 需要以下权限之一。要了解更多，包括如何选择权限，请参阅 Permissions。委派（工作或学校账户） MailboxSettings.ReadWrite 委派（个人 Microsoft 账户） MailboxSettings.ReadWrite 应用程序 MailboxSettings.ReadWrite

**Returns:** Created rule

```cpp
CreateRule(System::SharedPtr < Exchange::InboxRule > rule)
```

| 参数 | 描述 |
| --- | --- |
| rule | 将在收件箱中创建的规则 |

