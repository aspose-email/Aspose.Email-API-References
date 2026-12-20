---
title: "IGraphClient.GetOneNoteOperationStatus"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClient 方法。获取长时间运行的 OneNote 操作的状态。此适用于在响应中返回 OperationLocation 标头的操作，例如 CopyNotebook、CopyToNotebook、CopyToSectionGroup 和 CopyToSection。您可以轮询 OperationLocation 端点，直到 status 属性返回 completed 或 failed。如果状态为 completed，resourceLocation 属性包含资源端点 URI。如果状态为 failed，error 和 api.diagnostics 属性提供错误信息。"
type: docs
weight: 370
url: /zh/net/aspose.email.clients.graph/igraphclient/getonenoteoperationstatus/
---
## IGraphClient.GetOneNoteOperationStatus method

获取长期运行的 OneNote 操作的状态。这适用于在响应中返回 Operation-Location 标头的操作，例如 CopyNotebook、CopyToNotebook、CopyToSectionGroup 和 CopyToSection。您可以轮询 Operation-Location 端点，直到 status 属性返回 completed 或 failed。如果状态为 completed，resourceLocation 属性包含资源端点 URI。如果状态为 failed，error 和 @api.diagnostics 属性提供错误信息。

```csharp
public OnenoteOperation GetOneNoteOperationStatus(string operationId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| operationId | 字符串 | 操作 id |

### 另请参见

* class [OnenoteOperation](../../onenoteoperation/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)


