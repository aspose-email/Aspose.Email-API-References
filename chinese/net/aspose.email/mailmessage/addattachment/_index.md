---
title: "MailMessage.AddAttachment"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MailMessage 方法。向邮件添加附件"
type: docs
weight: 390
url: /zh/net/aspose.email/mailmessage/addattachment/
---
## MailMessage.AddAttachment method

向邮件添加附件。

```csharp
public virtual void AddAttachment(Attachment attachment)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 附件 | Attachment | 要添加的附件。 |

## 示例

下面的示例展示了如何向 MailMessage 添加附件。

[C#]

```csharp
// 创建 MailMessage 类的实例
var eml = new MailMessage
{
	From = "sender@from.com",
	To = "receiver@to.com",
	Subject = "This is message",
	Body = "This is body"
};

// 加载附件
var attachment = new Attachment("1.txt");

// 在 MailMessage 类的实例中添加多个附件并将邮件保存到磁盘
eml.Attachments.Add(attachment);

eml.AddAttachment(new Attachment("1.jpg"));
eml.AddAttachment(new Attachment("1.doc"));
eml.AddAttachment(new Attachment("1.rar"));
eml.AddAttachment(new Attachment("1.pdf"));
eml.Save("AddAttachments.eml");
```

[Visual Basic]

```csharp
' Create an instance of MailMessage class
Dim eml = New MailMessage With {
  .From = "sender@from.com",
	.[To] = "receiver@to.com",
	.Subject = "This is message",
	.Body = "This is body"
		}

' Load an attachment
Dim attachment = New Attachment("1.txt")

' Add Multiple Attachment in instance of MailMessage class and Save message to disk
eml.Attachments.Add(attachment)

eml.AddAttachment(New Attachment("1.jpg"))
eml.AddAttachment(New Attachment("1.doc"))
eml.AddAttachment(New Attachment("1.rar"))
eml.AddAttachment(New Attachment("1.pdf"))
eml.Save("AddAttachments.eml")
```

### 另请参见

* class [Attachment](../../attachment/)
* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)


