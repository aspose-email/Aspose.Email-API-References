---
title: "Aspose::Email::MsgSaveOptions 类"
linktitle: "MsgSaveOptions"
articleTitle: "MsgSaveOptions"
second_title: "Aspose.Email for C++"
description: "此类允许用户在以 Msg（ASCII）和 Msg（Unicode）格式保存 MailMessage 时指定其他设置。"
type: docs
weight: 10
url: /zh/cpp/aspose.email/msgsaveoptions/
---

## MsgSaveOptions class

**Inherits:** Aspose::Email::SaveOptions

此类允许用户在以 Msg（ASCII）和 Msg（Unicode）格式保存 MailMessage 时指定其他设置。

以下示例展示了如何在保留日期的情况下保存为 MSG。

```csharp
// 通过指定 MessageFormat 初始化并加载现有的 EML 文件
var eml = MailMessage.Load("Message.eml");
 
// 以保留日期的方式保存为 msg
var msgSaveOptions = new MsgSaveOptions(MailMessageSaveType.OutlookMessageFormatUnicode)
{
    PreserveOriginalDates = true
};
 
eml.Save("outTest_out.msg", msgSaveOptions);
```

```vb
' Initialize and Load an existing EML file by specifying the MessageFormat
Dim eml = MailMessage.Load("Message.eml")
 
' Save as msg with preserved dates
    Dim msgSaveOptions = New MsgSaveOptions(MailMessageSaveType.OutlookMessageFormatUnicode) With {
        .PreserveOriginalDates = True
    }
 
eml.Save("outTest_out.msg", msgSaveOptions)
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MsgSaveOptions](./msgsaveoptions/) | 初始化此类的新实例，可用于以 Msg(ASCII) 和 Msg(Unicode) 格式保存 MailMessage。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [get_PreserveOriginalDates](./get_preserveoriginaldates/) | 获取一个值，指示在保存消息时是否需要生成新的保存和修改日期。默认情况下该值为 true，意味着创建和修改日期将不会设置为 DateTime.Now。 |
| [get_PreserveSignature](./get_preservesignature/) | 如果要保留签名，请设置为 true。 |
| [get_SaveAsTemplate](./get_saveastemplate/) | 如果需要保存为 Outlook 文件模板（OFT 格式），请设为 true。 |
| [set_PreserveOriginalDates](./set_preserveoriginaldates/) | 设置一个值，指示在保存消息时是否需要生成新的保存和修改日期。默认情况下该值为 true，意味着创建和修改日期将不会设置为 DateTime.Now。 |
| [set_PreserveSignature](./set_preservesignature/) | 如果要保留签名，请设置为 true。 |
| [set_SaveAsTemplate](./set_saveastemplate/) | 如果需要保存为 Outlook 文件模板（OFT 格式），请设为 true。 |

