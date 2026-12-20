---
title: "类 MapiDistributionListSaveOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiDistributionListSaveOptions 类。用于保存通讯组列表的选项"
type: docs
weight: 17350
url: /zh/net/aspose.email.mapi/mapidistributionlistsaveoptions/
---
## MapiDistributionListSaveOptions class

保存通讯组的选项。

```csharp
public sealed class MapiDistributionListSaveOptions : ContactSaveOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiDistributionListSaveOptions](mapidistributionlistsaveoptions/)(ContactSaveFormat) | 初始化一个新的 `MapiDistributionListSaveOptions` 类实例，该实例保存为指定的格式。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| static [Default](../../aspose.email.mapi/mapidistributionlistsaveoptions/default/) { get; } | 获取保存为 MSG 格式的新选项。 |
| [ProductId](../../aspose.email.mapi/contactsaveoptions/productid/) { get; set; } | 获取或设置创建 vCard 的产品标识符，写入其 `PRODID` 属性。 |
| [SaveFormat](../../aspose.email.mapi/contactsaveoptions/saveformat/) { get; } | 获取此选项对象保存到的格式。 |
| [Version](../../aspose.email.mapi/contactsaveoptions/version/) { get; set; } | 获取或设置要写入的 vCard 版本。仅在将联系人保存为 vCard 时使用。 |

## 备注

格式在构造函数中设置：MSG 或 vCard。WebDAV 不支持通讯组列表。

### 另请参见

* class [ContactSaveOptions](../contactsaveoptions/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


