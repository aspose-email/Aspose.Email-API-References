---
title: "Aspose::Email::Clients::Graph::IGraphClient::UpdateOverride 方法"
linktitle: "UpdateOverride"
articleTitle: "UpdateOverride"
second_title: "Aspose.Email for C++"
description: "按指定方式更改覆盖的 classifyAs 字段。"
type: docs
weight: 690
url: /zh/cpp/aspose.email.clients.graph/igraphclient/updateoverride/
---

## UpdateOverride {#updateoverride}

按指定方式更改覆盖规则的 classifyAs 字段。此方法不能更改 ClassificationOverride 实例中的其他字段。如果已存在某发件人的覆盖规则且其显示名称发生更改，可使用 CreateOrUpdateOverride 强制更新现有覆盖规则中的 name 字段。如果已存在某发件人的覆盖规则且其 SMTP 地址发生更改，唯一的\"update\"方式是删除现有覆盖规则并使用新 SMTP 地址创建新规则。权限：调用此 API 需要以下权限之一。了解更多，包括如何选择权限，请参阅 Permissions。委派（工作或学校账户） Mail.ReadWrite 委派（个人 Microsoft 账户） Mail.ReadWrite 应用 程序 Mail.ReadWrite

**Returns:** virtual System::SharedPtr < ClassificationOverride > Aspose::Email::Clients::Graph::

```cpp
UpdateOverride(System::SharedPtr < ClassificationOverride > classificationOverride)
```

| 参数 | 描述 |
| --- | --- |
| classificationOverride | 要更新的分类覆盖 |

