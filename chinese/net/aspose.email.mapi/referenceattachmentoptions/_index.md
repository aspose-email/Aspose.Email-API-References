---
title: "类 ReferenceAttachmentOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.ReferenceAttachmentOptions 类。引用附件的选项，即指向云存储（如 OneDrive）中文件的链接，而不是文件本身。"
type: docs
weight: 18000
url: /zh/net/aspose.email.mapi/referenceattachmentoptions/
---
## ReferenceAttachmentOptions class

引用附件的选项：指向云存储（如 OneDrive）中文件的链接，而不是文件本身。

```csharp
public class ReferenceAttachmentOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ReferenceAttachmentOptions](referenceattachmentoptions/)(string, string, string) | 使用链接、URL 和提供程序初始化 `ReferenceAttachmentOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [IsFolder](../../aspose.email.mapi/referenceattachmentoptions/isfolder/) { get; set; } | 获取或设置一个值，指示引用附件是否为文件夹。默认值为 **false**。 |
| [OriginalPermissionType](../../aspose.email.mapi/referenceattachmentoptions/originalpermissiontype/) { get; set; } | 获取或设置引用附件的原始权限类型。用于在任何修改之前指定原始权限级别。默认值为 **None**。 |
| [PermissionType](../../aspose.email.mapi/referenceattachmentoptions/permissiontype/) { get; set; } | 获取或设置引用附件的权限类型。指示授予的访问级别。默认值为 **AnyoneCanEdit**。 |
| [PreviewUrl](../../aspose.email.mapi/referenceattachmentoptions/previewurl/) { get; set; } | 获取或设置引用附件的预览 URL。若提供程序支持，此 URL 可用于生成资源的预览。默认值为 **Empty**。 |
| [ProviderEndpointUrl](../../aspose.email.mapi/referenceattachmentoptions/providerendpointurl/) { get; set; } | 获取或设置提供程序端点 URL。通常用于指定云提供程序 API 的基础 URL。默认值为 **Empty**。 |
| [ProviderName](../../aspose.email.mapi/referenceattachmentoptions/providername/) { get; set; } | 获取或设置存储提供程序的名称，例如 `OneDrive`。 |
| [SharedLink](../../aspose.email.mapi/referenceattachmentoptions/sharedlink/) { get; set; } | 获取或设置云存储中文件的共享链接。 |
| [ThumbnailUrl](../../aspose.email.mapi/referenceattachmentoptions/thumbnailurl/) { get; set; } | 获取或设置引用附件的缩略图 URL。该 URL 指向资源的缩略图图像，用于可视化表示。默认值为 **Empty**。 |
| [Url](../../aspose.email.mapi/referenceattachmentoptions/url/) { get; set; } | 获取或设置文件的直接 URL。 |

## 备注

将实例传递给 [`Add`](../mapiattachmentcollection/add/)。

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


