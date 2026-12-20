---
title: "MailMessage.AddAttachment"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MailMessage. Добавляет вложение к сообщению"
type: docs
weight: 390
url: /ru/net/aspose.email/mailmessage/addattachment/
---
## MailMessage.AddAttachment method

Добавляет вложение к сообщению.

```csharp
public virtual void AddAttachment(Attachment attachment)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| вложение | Вложение | Вложение для добавления. |

## Примеры

Следующий пример показывает, как добавить вложения в MailMessage.

[C#]

```csharp
// Создайте экземпляр класса MailMessage
var eml = new MailMessage
{
	From = "sender@from.com",
	To = "receiver@to.com",
	Subject = "This is message",
	Body = "This is body"
};

// Загрузите вложение
var attachment = new Attachment("1.txt");

// Добавьте несколько вложений в экземпляр класса MailMessage и сохраните сообщение на диск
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

### См. также

* class [Attachment](../../attachment/)
* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)


