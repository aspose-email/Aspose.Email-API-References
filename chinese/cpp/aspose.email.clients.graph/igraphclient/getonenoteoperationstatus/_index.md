---
title: "Aspose::Email::Clients::Graph::IGraphClient::GetOneNoteOperationStatus 方法"
linktitle: "GetOneNoteOperationStatus"
articleTitle: "GetOneNoteOperationStatus"
second_title: "Aspose.Email for C++"
description: "获取长时间运行的 OneNote 操作的状态。"
type: docs
weight: 360
url: /zh/cpp/aspose.email.clients.graph/igraphclient/getonenoteoperationstatus/
---

## GetOneNoteOperationStatus {#getonenoteoperationstatus}

获取长期运行的 OneNote 操作的状态。这适用于在响应中返回 Operation-Location 标头的操作，例如 CopyNotebook、CopyToNotebook、CopyToSectionGroup 和 CopyToSection。您可以轮询 Operation-Location 端点，直至 status 属性返回 completed（已完成）或 failed（已失败）。如果状态为 completed，resourceLocation 属性包含资源端点 URI。如果状态为 failed，error 和 @api.diagnostics 属性提供错误信息。

**Returns:** virtual System::SharedPtr < OnenoteOperation > Aspose::Email::Clients::Graph::

```cpp
GetOneNoteOperationStatus(System::String operationId)
```

| 参数 | 描述 |
| --- | --- |
| operationId | 操作 ID |

