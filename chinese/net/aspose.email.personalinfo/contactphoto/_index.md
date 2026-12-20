---
title: "类 ContactPhoto"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.ContactPhoto 类。表示与联系人关联的照片图像。"
type: docs
weight: 18330
url: /zh/net/aspose.email.personalinfo/contactphoto/
---
## ContactPhoto class

表示与联系人关联的照片图像。

```csharp
public class ContactPhoto
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ContactPhoto](contactphoto/)(byte[], MapiContactPhotoImageFormat) | 使用指定的图像数据和格式初始化 `ContactPhoto` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Data](../../aspose.email.personalinfo/contactphoto/data/) { get; } | 获取图像数据。 |
| [Id](../../aspose.email.personalinfo/contactphoto/id/) { get; } | 获取对象的标识信息。 |
| [PhotoImageFormat](../../aspose.email.personalinfo/contactphoto/photoimageformat/) { get; } | 获取照片类型。 |

## 备注

此类将联系人照片数据存储为字节数组，并包含图像格式信息。使用 [`Photo`](../contact/photo/) 将照片分配给联系人。

受支持的图像格式由 [`MapiContactPhotoImageFormat`](../../aspose.email.mapi/mapicontactphotoimageformat/) 定义，包括 JPEG、PNG 以及其他常见图像格式。

## 示例

[C#]

```csharp
var contact = new Contact();
contact.GivenName = "John";
contact.Surname = "Doe";

// 从文件加载照片
byte[] photoData = File.ReadAllBytes("photo.jpg");
var photo = new ContactPhoto(photoData, MapiContactPhotoImageFormat.Jpeg);

// 将照片分配给联系人
contact.Photo = photo;
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


