---
title: "类 FolderCreationOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Storage.Pst.FolderCreationOptions 类。用于使用 FolderInfo.AddSubFolder 创建子文件夹的选项，包括名称是否为路径、名称比较方式以及新文件夹的容器类。"
type: docs
weight: 19230
url: /zh/net/aspose.email.storage.pst/foldercreationoptions/
---
## FolderCreationOptions class

使用 `FolderInfo.AddSubFolder` 创建子文件夹的选项：名称是否为路径、名称比较方式以及新文件夹的容器类。

```csharp
public class FolderCreationOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [FolderCreationOptions](foldercreationoptions/#constructor)() | 使用默认设置初始化 `FolderCreationOptions` 类的新实例：名称不是路径，名称比较时不区分大小写，且容器类为 `IPF.Note`。 |
| [FolderCreationOptions](foldercreationoptions/#constructor_1)(bool, bool) | 使用指定的参数初始化 `FolderCreationOptions` 类的新实例。 |
| [FolderCreationOptions](foldercreationoptions/#constructor_2)(bool, bool, string) | 使用指定的参数初始化 `FolderCreationOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [AllowNameCaseDifference](../../aspose.email.storage.pst/foldercreationoptions/allownamecasedifference/) { get; set; } | 获取或设置一个值，指示在比较文件夹名称时是否允许大小写差异。 |
| [ContainerClass](../../aspose.email.storage.pst/foldercreationoptions/containerclass/) { get; set; } | 获取或设置新文件夹的容器类，该类定义其包含的项目类型，例如邮件使用 `IPF.Note`，日历使用 `IPF.Appointment`。 |
| [CreateHierarchy](../../aspose.email.storage.pst/foldercreationoptions/createhierarchy/) { get; set; } | 获取或设置一个值，指示是否创建父文件夹的层级结构。 |
| [EnforceContainerClassMatching](../../aspose.email.storage.pst/foldercreationoptions/enforcecontainerclassmatching/) { get; set; } | 获取或设置一个值，指示新文件夹的容器类是否必须与其父文件夹的容器类匹配。 |

### 另请参见

* namespace [Aspose.Email.Storage.Pst](../../aspose.email.storage.pst/)
* assembly [Aspose.Email](../../)


