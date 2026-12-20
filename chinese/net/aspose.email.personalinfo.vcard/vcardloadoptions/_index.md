---
title: "类 VCardLoadOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardLoadOptions 类。表示加载 VCardContact 的附加选项。"
type: docs
weight: 18700
url: /zh/net/aspose.email.personalinfo.vcard/vcardloadoptions/
---
## VCardLoadOptions class

表示加载[`VCardContact`](../vcardcontact/)的附加选项。

```csharp
public class VCardLoadOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [VCardLoadOptions](vcardloadoptions/)() | 默认构造函数。 |

## 备注

将此类的实例传递给[`VCardContact`](../vcardcontact/)的某个 `Load` 方法。目前唯一的设置是 PreferredEncoding，它用于处理未指明编码的非 ASCII 文本文件。

## 示例

[C#]

```csharp
var loadOptions = new VCardLoadOptions();
loadOptions.PreferredEncoding = Encoding.UTF8;

var contact = VCardContact.Load("john-doe.vcf", loadOptions);
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


