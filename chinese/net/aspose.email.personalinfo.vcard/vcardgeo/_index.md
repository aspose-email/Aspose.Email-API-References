---
title: "类 VCardGeo"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardGeo 类。表示 vCard GEO 的地理位置属性，即联系人的坐标。"
type: docs
weight: 18650
url: /zh/net/aspose.email.personalinfo.vcard/vcardgeo/
---
## VCardGeo class

表示 vCard (GEO) 的地理位置属性：联系人的坐标。

```csharp
public sealed class VCardGeo
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [VCardGeo](vcardgeo/)() | 使用坐标均为零初始化 `VCardGeo` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Latitude](../../aspose.email.personalinfo.vcard/vcardgeo/latitude/) { get; set; } | 获取或设置位置的纬度。 |
| [Longitude](../../aspose.email.personalinfo.vcard/vcardgeo/longitude/) { get; set; } | 获取或设置位置的经度。 |

## 备注

联系人的位置存放在 [`Geo`](../vcardcontact/geo/)。它通常指向联系人地址所描述的地点。

## 示例

[C#]

```csharp
var geo = new VCardGeo();
geo.Latitude = 40.7128f;
geo.Longitude = -74.0060f;
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


