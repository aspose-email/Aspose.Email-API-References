---
title: "IGraphClient.CopyNotebook"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClient 方法。将笔记本复制到目标文档库的 Notebooks 文件夹。如果文件夹不存在，则会创建。对于复制操作，遵循异步调用模式：首先调用 Copy 操作，然后轮询操作端点以获取结果。权限 调用此 API 需要以下权限之一。Delegated 工作或学校帐户 Notes.Create Notes.ReadWrite Notes.ReadWrite.All Delegated 个人 Microsoft 帐户 Notes.Create Notes.ReadWrite Application Notes.ReadWrite.All"
type: docs
weight: 120
url: /zh/net/aspose.email.clients.graph/igraphclient/copynotebook/
---
## IGraphClient.CopyNotebook method

将笔记本复制到目标文档库的 Notebooks 文件夹。如果该文件夹不存在，则会创建。对于复制操作，您需要遵循异步调用模式：首先调用 Copy 操作，然后轮询操作端点以获取结果。权限 调用此 API 需要以下权限之一。委托（工作或学校账户） Notes.Create、Notes.ReadWrite、Notes.ReadWrite.All 委托（个人 Microsoft 账户） Notes.Create、Notes.ReadWrite 应用程序 Notes.ReadWrite.All

```csharp
public string CopyNotebook(string itemId, string groupId, string renameAs)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemId | 字符串 | 要复制的项目 ID |
| groupId | 字符串 | 要复制到的组的 id。仅在复制到 Office 365 组时使用。 |
| renameAs | 字符串 | 复制的名称。默认使用现有项目的名称。 |

### 返回值

如果成功，此方法返回一个 Operation-Location 字符串。您可以使用此值获取操作的状态。

### 另请参见

* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)


