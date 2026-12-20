---
title: "枚举 VCardValueLocation"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardValueLocation 枚举。枚举 vCard 属性值可以存储在文件本身或作为对其的引用的方式。"
type: docs
weight: 18840
url: /zh/net/aspose.email.personalinfo.vcard/vcardvaluelocation/
---
## VCardValueLocation enumeration

枚举 VCard 属性值的存储方式：存储在文件本身或作为对其的引用。

```csharp
public enum VCardValueLocation
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| INLINE | `0` | 该值存储在 vCard 本身，这是默认方式。 |
| URL | `1` | 该值是指向数据的 URL。 |
| CID | `2` | 该值是一个内容标识符，指向 vCard 所随消息的 MIME 部分。 |
| URI | `3` | 该值是指向数据的 URI；这是 vCard 4.0 使用的形式。 |

## 备注

这对应于 vCard 属性的 VALUE 参数。对于携带二进制数据的属性很重要，例如 [`VCardPhoto`](../vcardphoto/) 和 [`VCardSound`](../vcardsound/)，其中数据可以嵌入文件中或保留在外部并通过地址指向。

### 另请参见

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


