---
title: "FolderCreationOptions.AllowNameCaseDifference"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FolderCreationOptions 属性。获取或设置一个值，指示在比较文件夹名称时是否允许名称大小写差异。"
type: docs
weight: 20
url: /zh/net/aspose.email.storage.pst/foldercreationoptions/allownamecasedifference/
---
## FolderCreationOptions.AllowNameCaseDifference property

获取或设置一个值，指示在比较文件夹名称时是否允许大小写差异。

```csharp
public bool AllowNameCaseDifference { get; set; }
```

### Property Value

`true` 表示在比较文件夹名称时应允许名称大小写差异；否则为 `false`。默认值为 `false`。

## 备注

当 `true` 时，仅在大小写上与现有文件夹名称不同的文件夹会被创建为独立的文件夹。当 `false` 时，名称比较不区分大小写，添加一个名称与现有文件夹匹配的文件夹会抛出 `InvalidOperationException`。

### 另请参见

* class [FolderCreationOptions](../)
* namespace [Aspose.Email.Storage.Pst](../../foldercreationoptions/)
* assembly [Aspose.Email](../../../)


