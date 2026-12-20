---
title: "FolderInfo.GetPredefinedType"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FolderInfo 方法。获取此文件夹对应的标准 Outlook 文件夹，例如收件箱或已发送邮件"
type: docs
weight: 290
url: /zh/net/aspose.email.storage.pst/folderinfo/getpredefinedtype/
---
## FolderInfo.GetPredefinedType method

获取此文件夹对应的标准 Outlook 文件夹，例如收件箱或已发送邮件。

```csharp
public StandardIpmFolder GetPredefinedType(bool getForTopLevelParent)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| getForTopLevelParent | 布尔 | `true` 表示检查此文件夹所属的顶层文件夹，以判断它是否位于标准文件夹中；`false` 表示检查此文件夹本身。 |

### 返回值

返回 [`StandardIpmFolder`](../../standardipmfolder/) 的值，如果文件夹不是标准文件夹，则为 `StandardIpmFolder.Unspecified`。

## 备注

使用它来判断文件夹是否是或位于标准 Outlook 文件夹之一内部。

### 另请参见

* enum [StandardIpmFolder](../../standardipmfolder/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


