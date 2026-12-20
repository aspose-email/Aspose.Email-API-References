---
title: "类 SaveOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.SaveOptions 类。它作为在将 MailMessage 保存为各种电子邮件格式（EML、EMLX、MSG、MHTML、HTML 等）时的格式特定选项的抽象基类。此类提供通用的配置属性，例如自定义进度处理程序和保存类型配置。"
type: docs
weight: 18930
url: /zh/net/aspose.email/saveoptions/
---
## SaveOptions class

在将 [`MailMessage`](../mailmessage/) 保存为各种电子邮件格式（EML、EMLX、MSG、MHTML、HTML 等）时，充当格式特定选项的抽象基类。此类提供通用的配置属性，例如自定义进度处理程序和保存类型配置。

```csharp
public abstract class SaveOptions
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [CustomProgressHandler](../../aspose.email/saveoptions/customprogresshandler/) { get; set; } | 获取或设置在保存过程中调用的处理程序。 |
| [MailMessageSaveType](../../aspose.email/saveoptions/mailmessagesavetype/) { get; set; } | 获取或设置选项保存的格式。 |
| static [DefaultEml](../../aspose.email/saveoptions/defaulteml/) { get; } | 获取用于保存为 EML 的默认设置的新选项。 |
| static [DefaultEmlx](../../aspose.email/saveoptions/defaultemlx/) { get; } | 获取用于保存为 EMLX 的默认设置的新选项。 |
| static [DefaultHtml](../../aspose.email/saveoptions/defaulthtml/) { get; } | 获取用于保存为 HTML 的默认设置的新选项。 |
| static [DefaultMhtml](../../aspose.email/saveoptions/defaultmhtml/) { get; } | 获取使用默认设置的保存为 MHTML 的新选项。 |
| static [DefaultMsg](../../aspose.email/saveoptions/defaultmsg/) { get; } | 获取使用默认设置的保存为带 ANSI 字符串的 MSG 的新选项。 |
| static [DefaultMsgUnicode](../../aspose.email/saveoptions/defaultmsgunicode/) { get; } | 获取使用默认设置的保存为带 Unicode 字符串的 MSG 的新选项。 |
| static [DefaultOft](../../aspose.email/saveoptions/defaultoft/) { get; } | 获取使用默认设置的保存为 Outlook 模板 (OFT) 的新选项。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [CreateSaveOptions](../../aspose.email/saveoptions/createsaveoptions/)(MailMessageSaveType) | 创建与指定格式匹配的类的保存选项。 |

## 备注

此类旨在被具体的特定格式类继承，例如 [`EmlSaveOptions`](../emlsaveoptions/)、[`MsgSaveOptions`](../msgsaveoptions/)、[`HtmlSaveOptions`](../htmlsaveoptions/) 和 [`MhtSaveOptions`](../mhtsaveoptions/)。不要直接实例化此类。请使用特定格式的子类或类似 [`DefaultEml`](./defaulteml/)、[`DefaultMsg`](./defaultmsg/)、[`DefaultHtml`](./defaulthtml/) 等静态工厂方法。

### 另请参见

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


