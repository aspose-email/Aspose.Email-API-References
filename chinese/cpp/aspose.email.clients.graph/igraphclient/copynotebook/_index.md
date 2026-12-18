---
title: "Aspose::Email::Clients::Graph::IGraphClient::CopyNotebook 方法"
linktitle: "CopyNotebook"
articleTitle: "CopyNotebook"
second_title: "Aspose.Email for C++"
description: "将笔记本复制到目标文档库的 Notebooks 文件夹中。"
type: docs
weight: 30
url: /zh/cpp/aspose.email.clients.graph/igraphclient/copynotebook/
---

## CopyNotebook {#copynotebook}

将笔记本复制到目标 Documents 库的 Notebooks 文件夹。如果该文件夹不存在，则会创建它。对于 Copy 操作，您需要遵循异步调用模式：首先调用 Copy 操作，然后轮询操作端点以获取结果。权限：调用此 API 需要以下权限之一。委托（工作或学校账户）Notes.Create、Notes.ReadWrite、Notes.ReadWrite.All 委托（个人 Microsoft 账户）Notes.Create、Notes.ReadWrite 应用程序 Notes.ReadWrite.All

**Returns:** If successful, this method returns an Operation-Location string. You may use this value to get the status of the operation.

```cpp
CopyNotebook(System::String itemId, System::String groupId, System::String renameAs)
```

| 参数 | 描述 |
| --- | --- |
| itemId | 待复制的项目 ID |
| groupId | 要复制到的组的 ID。仅在复制到 Office 365 组时使用。 |
| renameAs | 复制的名称。默认使用现有项目的名称。 |

