---
title: "类 VCardSecurity"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardSecurity 类。表示 vCard 的安全属性，包括联系人的公钥以及 vCard 可共享的范围"
type: docs
weight: 18750
url: /zh/net/aspose.email.personalinfo.vcard/vcardsecurity/
---
## VCardSecurity class

表示 vCard 的安全属性：联系人的公钥以及 vCard 可共享的范围。

```csharp
public sealed class VCardSecurity
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [VCardSecurity](vcardsecurity/)() | 初始化 `VCardSecurity` 类的新实例，未设置密钥。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [AccessClass](../../aspose.email.personalinfo.vcard/vcardsecurity/accessclass/) { get; set; } | 获取或设置 vCard 可共享的范围。 |
| [Encoding](../../aspose.email.personalinfo.vcard/vcardsecurity/encoding/) { get; set; } | 获取或设置密钥存储的编码方式。 |
| [Key](../../aspose.email.personalinfo.vcard/vcardsecurity/key/) { get; set; } | 获取或设置联系人的公钥或认证证书。 |
| [MediaType](../../aspose.email.personalinfo.vcard/vcardsecurity/mediatype/) { get; set; } | 获取或设置公钥的媒体类型。 |
| [Type](../../aspose.email.personalinfo.vcard/vcardsecurity/type/) { get; set; } | 获取或设置公钥的类型。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [SaveToPEM](../../aspose.email.personalinfo.vcard/vcardsecurity/savetopem/#savetopem)(Stream) | 以 PEM 格式将密钥保存到流中。 |
| [SaveToPEM](../../aspose.email.personalinfo.vcard/vcardsecurity/savetopem/#savetopem_1)(string) | 以 PEM 格式将密钥保存到文件中。 |

## 备注

此组通过[`Security`](../vcardcontact/security/)访问。它汇集了 vCard 的 KEY 和 CLASS 属性。使用[`SaveToPEM`](./savetopem/)将密钥写出为证书文件。

## 示例

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");

if (contact.Security.Key != null)
{
    contact.Security.SaveToPEM("john-doe.pem");
}
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


