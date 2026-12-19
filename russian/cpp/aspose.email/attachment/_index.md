---
title: "Класс Aspose::Email::Attachment"
linktitle: "Вложение"
articleTitle: "Вложение"
second_title: "Aspose.Email for C++"
description: "Представляет вложение электронной почты."
type: docs
weight: 10
url: /ru/cpp/aspose.email/attachment/
---

## Attachment class

**Inherits:** Aspose::Email::AttachmentBase, Aspose::Email::IPreferredTextEncodingProvider

Представляет вложение электронной почты.

В следующем примере показано, как добавить и удалить Attachment из MailMessage.

```csharp
// Создайте экземпляр класса MailMessage
var eml = new MailMessage {From = "sender@sender.com", To = "receiver@gmail.com"};
 
// Загрузите вложение
var attachment = new Attachment("1.txt");
eml.Attachments.Add(attachment);
 
// Удалите вложение из вашего MailMessage
eml.Attachments.Remove(attachment);
```

```vb
' Create an instance of MailMessage class
Dim eml = New MailMessage With {
  .From = "sender@sender.com",
            .[To] = "receiver@gmail.com"
        }
 
' Load an attachment
Dim attachment = New Attachment("1.txt")
eml.Attachments.Add(attachment)
 
' Remove attachment from your MailMessage
eml.Attachments.Remove(attachment)
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Attachment (9 overloads)](./attachment/) | Инициализирует новый экземпляр класса Attachment. |

## Методы

| Имя | Описание |
| --- | --- |
| [Clone](./clone/) |  |
| [ConvertToMapiAttachment](./converttomapiattachment/) | Реализует Aspose::Email::AttachmentBase. |
| [CreateAttachmentFromString (3 overloads)](./createattachmentfromstring/) | Создаёт вложение из строки. |
| [CreateName](./createname/) |  |
| [get_ContentDisposition](./get_contentdisposition/) | Получает заголовок Content-Disposition |
| [get_CreatedName](./get_createdname/) | Создано имя из темы в случае, когда attachment имеет тип message/rfc822 |
| [get_Id](./get_id/) | Идентификатор объекта |
| [get_IsEmbeddedMessage](./get_isembeddedmessage/) | Возвращает значение, указывающее, является ли вложение встроенным сообщением. |
| [get_IsTnef](./get_istnef/) | Возвращает значение, указывающее, является ли вложение сообщением в формате TNEF. |
| [get_IsUri](./get_isuri/) | Возвращает значение, указывающее, является ли вложение URI-вложением. |
| [get_Name](./get_name/) | Получает имя вложения |
| [get_NameEncoding](./get_nameencoding/) | Получает кодировку имени вложения |
| [get_PreferredTextEncoding](./get_preferredtextencoding/) | Получает предпочтительную кодировку текста |
| [get_UniqueId](./get_uniqueid/) | Получает уникальный идентификатор вложения, который будет постоянным для каждого запуска приложения. |
| [set_CreatedName](./set_createdname/) | Создано имя из темы в случае, когда attachment имеет тип message/rfc822 |
| [set_Name](./set_name/) | Устанавливает имя вложения |
| [set_NameEncoding](./set_nameencoding/) | Устанавливает кодировку имени вложения |
| [set_PreferredTextEncoding](./set_preferredtextencoding/) | Устанавливает предпочтительную кодировку текста |
| [ToCalendarAttachmentProperty](./tocalendarattachmentproperty/) |  |
| [CollectionNum](./collectionnum/) |  |
| [isUri](./isuri/) |  |

