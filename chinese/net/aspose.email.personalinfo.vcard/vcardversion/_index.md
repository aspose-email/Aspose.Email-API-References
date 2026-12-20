---
title: "枚举 VCardVersion"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardVersion 枚举。枚举 vCard 格式的版本"
type: docs
weight: 18850
url: /zh/net/aspose.email.personalinfo.vcard/vcardversion/
---
## VCardVersion enumeration

枚举 vCard 格式的版本。

```csharp
public enum VCardVersion
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| V21 | `0` | vCard 版本 2.1，默认且支持最广的版本。 |
| V30 | `1` | vCard 版本 3.0，定义于 RFC 2426。 |
| V40 | `2` | vCard 版本 4.0，定义于 RFC 6350。 |

## 备注

该版本决定 vCard 文件可能包含哪些属性以及它们的写入方式。将其传递给 [`VCardSaveOptions`](../vcardsaveoptions/vcardsaveoptions/) 以选择联系人保存的版本；加载时会从文件本身检测版本。

版本 2.1 是支持最广的，而 4.0（定义于 RFC 6350）是功能最强的。

## 示例

[C#]

```csharp
contact.Save("john-doe.vcf", new VCardSaveOptions(VCardVersion.V30));
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


