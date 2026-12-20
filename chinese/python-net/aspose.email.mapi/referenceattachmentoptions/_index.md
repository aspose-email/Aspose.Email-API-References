---
title: "ReferenceAttachmentOptions"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 810
url: /zh/python-net/aspose.email.mapi/referenceattachmentoptions/
---

## ReferenceAttachmentOptions class

表示向 MAPI 消息添加引用附件的配置选项。

ReferenceAttachmentOptions 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| ReferenceAttachmentOptions(shared_link, url, provider_name) | 初始化 ReferenceAttachmentOptions 类的新实例 |
## 属性
| 名称 | 描述 |
| :- | :- |
| shared_link | 获取或设置引用附件的共享链接。<br/>            这是指向共享资源的 URL，例如云存储提供商上的文件。 |
| url | 获取或设置访问引用附件的直接 URL。<br/>            这可能指向提供商界面中的特定资源。 |
| provider_name | 获取或设置引用附件的提供商名称。<br/>            示例包括 "GoogleDrive"、"OneDrive" 等。 |
| permission_type | 获取或设置引用附件的权限类型。<br/>            表示授予的访问级别。<br/>            默认值为 AnyoneCanEdit。 |
| original_permission_type | 获取或设置引用附件的原始权限类型。<br/>            用于指定在任何修改之前的原始权限级别。<br/>            默认值为 None。 |
| is_folder | 获取或设置一个值，指示引用附件是否为文件夹。<br/>            默认值为 false。 |
| provider_endpoint_url | 获取或设置提供商端点 URL。<br/>            通常用于指定云提供商 API 的基础 URL。<br/>            默认值为 Empty。 |
| preview_url | 获取或设置引用附件的预览 URL。<br/>            如果提供商支持，此 URL 可用于生成资源的预览。<br/>            默认值为 Empty。 |
| thumbnail_url | 获取或设置引用附件的缩略图 URL。<br/>            该 URL 指向资源的缩略图图像，用于可视化表示。<br/>            默认值为 Empty。 |

### 另请参阅

* namespace [aspose.email.mapi](/email/python-net/aspose.email.mapi/)
* assembly [Aspose.Email](/email/python-net/)

