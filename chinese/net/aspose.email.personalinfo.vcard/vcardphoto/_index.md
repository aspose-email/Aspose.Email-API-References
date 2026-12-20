---
title: "类 VCardPhoto"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardPhoto 类。表示 vCard 的 photo 属性，即联系人的照片或其组织的徽标。"
type: docs
weight: 18720
url: /zh/net/aspose.email.personalinfo.vcard/vcardphoto/
---
## VCardPhoto class

表示 vCard 的照片属性：联系人的照片或其组织的标志。

```csharp
public sealed class VCardPhoto
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [VCardPhoto](vcardphoto/)() | 初始化一个没有图像的 `VCardPhoto` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Data](../../aspose.email.personalinfo.vcard/vcardphoto/data/) { get; set; } | 获取或设置嵌入在 vCard 中的图像数据。 |
| [PhotoType](../../aspose.email.personalinfo.vcard/vcardphoto/phototype/) { get; set; } | 获取或设置照片的图像格式。 |
| [Uri](../../aspose.email.personalinfo.vcard/vcardphoto/uri/) { get; set; } | 获取或设置存储图像的地址。 |
| [ValueLocation](../../aspose.email.personalinfo.vcard/vcardphoto/valuelocation/) { get; set; } | 获取或设置图像是存储在 VCard 中还是从中引用。 |

## 备注

联系人的照片保存在[`Photo`](../vcardidentificationinfo/photo/)，其组织的徽标保存在[`Logo`](../vcardorganization/logo/)。

图像要么嵌入在 VCard 中，此时位于[`Data`](./data/)，要么位于外部并由[`Uri`](./uri/)指向。[`ValueLocation`](./valuelocation/) 指明适用哪种情况。

## 示例

[C#]

```csharp
var photo = new VCardPhoto();
photo.PhotoType = VCardPhotoType.JPEG;
photo.ValueLocation = VCardValueLocation.INLINE;
photo.Data = File.ReadAllBytes("john-doe.jpg");
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


