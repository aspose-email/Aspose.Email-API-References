---
title: "类 VCardUrl"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardUrl 类。表示 vCard 的 URL 属性，即属于联系人的网站地址。"
type: docs
weight: 18810
url: /zh/net/aspose.email.personalinfo.vcard/vcardurl/
---
## VCardUrl class

表示 vCard 的 URL 属性：属于联系人的网站地址。

```csharp
public sealed class VCardUrl
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [VCardUrl](vcardurl/)() | 使用无类型和无地址初始化 `VCardUrl` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Url](../../aspose.email.personalinfo.vcard/vcardurl/url/) { get; set; } | 获取或设置网站的地址。 |
| [UrlType](../../aspose.email.personalinfo.vcard/vcardurl/urltype/) { get; set; } | 获取或设置该地址指向的网站类型。 |

## 备注

联系人的 URL 存放在 [`Urls`](../vcardexplanatoryinfo/urls/)。设置 [`UrlType`](./urltype/) 以指明该地址指向的网站类型。

## 示例

[C#]

```csharp
var url = new VCardUrl();
url.Url = "https://www.company.com";
url.UrlType = VCardUrlType.WORK;
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


