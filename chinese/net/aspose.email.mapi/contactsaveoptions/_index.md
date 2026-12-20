---
title: "类 ContactSaveOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.ContactSaveOptions 类。控制联系人保存方式的选项的基类。派生类选择格式：VCardSaveOptions 用于 vCard，WebDavContactSaveOptions 用于 WebDAV，MapiContactSaveOptions 用于 MSG。"
type: docs
weight: 16690
url: /zh/net/aspose.email.mapi/contactsaveoptions/
---
## ContactSaveOptions class

控制联系人保存方式的选项的基类。派生类选择格式：[`VCardSaveOptions`](../../aspose.email.personalinfo.vcard/vcardsaveoptions/) 用于 vCard，[`WebDavContactSaveOptions`](../webdavcontactsaveoptions/) 用于 WebDAV，[`MapiContactSaveOptions`](../mapicontactsaveoptions/) 用于 MSG。

```csharp
public abstract class ContactSaveOptions
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [ProductId](../../aspose.email.mapi/contactsaveoptions/productid/) { get; set; } | 获取或设置创建 vCard 的产品标识符，写入其 `PRODID` 属性。 |
| [SaveFormat](../../aspose.email.mapi/contactsaveoptions/saveformat/) { get; } | 获取此选项对象保存到的格式。 |
| [Version](../../aspose.email.mapi/contactsaveoptions/version/) { get; set; } | 获取或设置要写入的 vCard 版本。仅在将联系人保存为 vCard 时使用。 |

## 备注

将实例传递给 [`Save`](../mapicontact/save/)。[`Version`](./version/) 仅适用于 vCard 输出；其他格式会忽略它。

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


