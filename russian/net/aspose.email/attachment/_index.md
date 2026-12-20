---
title: "Класс Attachment"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Attachment. Представляет вложение электронной почты, которое можно добавить к MailMessage. Этот класс предоставляет возможности управления содержимым вложения, именем, типом содержимого, кодировкой и диспозицией содержимого. Он поддерживает различные типы вложений, включая обычные файлы, вложенные сообщения (message/rfc822) и сообщения в формате TNEF."
type: docs
weight: 330
url: /ru/net/aspose.email/attachment/
---
## Attachment class

Представляет вложение электронной почты, которое можно добавить к [`MailMessage`](../mailmessage/). Этот класс предоставляет возможности управления содержимым вложения, именем, типом содержимого, кодировкой и диспозицией содержимого. Он поддерживает различные типы вложений, включая обычные файлы, вложенные сообщения (message/rfc822) и сообщения в формате TNEF.

```csharp
public class Attachment : AttachmentBase, IAttachment, IPreferredTextEncodingProvider
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Attachment](attachment/#constructor_3)(string) | Инициализирует новый экземпляр класса `Attachment` с содержимым файла. |
| [Attachment](attachment/#constructor)(Stream, ContentType) | Инициализирует новый экземпляр класса `Attachment` с содержимым потока. |
| [Attachment](attachment/#constructor_1)(Stream, string) | Инициализирует новый экземпляр класса `Attachment` с содержимым потока. |
| [Attachment](attachment/#constructor_4)(string, ContentType) | Инициализирует новый экземпляр класса `Attachment` с содержимым файла. |
| [Attachment](attachment/#constructor_5)(string, string) | Инициализирует новый экземпляр класса `Attachment` с содержимым файла. |
| [Attachment](attachment/#constructor_2)(Stream, string, string) | Инициализирует новый экземпляр класса `Attachment` с содержимым потока. |

## Свойства

| Имя | Описание |
| --- | --- |
| [ContentDisposition](../../aspose.email/attachment/contentdisposition/) { get; } | Получает заголовок `Content-Disposition` вложения, который указывает, отображается ли он встроенно или как файл, и содержит его имя файла и даты. |
| [ContentId](../../aspose.email/attachmentbase/contentid/) { get; set; } | Получает или задает идентификатор содержимого части, по которому HTML ссылается на неё с помощью URL `cid:`. |
| [ContentStream](../../aspose.email/attachmentbase/contentstream/) { get; set; } | Получает или задает поток, содержащий данные. |
| [ContentType](../../aspose.email/attachmentbase/contenttype/) { get; set; } | Получает или задает тип содержимого части: её тип медиа, имя и набор символов. |
| virtual [Headers](../../aspose.email/attachmentbase/headers/) { get; } | Получает MIME‑заголовки части. |
| [IsEmbeddedMessage](../../aspose.email/attachment/isembeddedmessage/) { get; } | Получает значение, указывающее, является ли вложение прикреплённым e-mail сообщением (`message/rfc822`). |
| [IsTnef](../../aspose.email/attachment/istnef/) { get; } | Получает значение, указывающее, является ли вложение сообщением в формате TNEF (winmail.dat). |
| [IsUri](../../aspose.email/attachment/isuri/) { get; } | Получает значение, указывающее, является ли вложение ссылкой на содержимое в другом месте, а не самим содержимым. |
| [Name](../../aspose.email/attachment/name/) { get; set; } | Получает или задает имя файла вложения. |
| [NameEncoding](../../aspose.email/attachment/nameencoding/) { get; set; } | Получает или задает кодировку, используемую для имени файла вложения в заголовках. |
| [PreferredTextEncoding](../../aspose.email/attachment/preferredtextencoding/) { get; set; } | Получает или задает кодировку, используемую для текста вложения, когда другая кодировка не указана. |
| [TransferEncoding](../../aspose.email/attachmentbase/transferencoding/) { get; set; } | Получает или задает способ кодирования содержимого для передачи, например Base64 или quoted-printable. |
| [UniqueId](../../aspose.email/attachmentbase/uniqueid/) { get; } | Получает идентификатор части, который остаётся неизменным в течение работы приложения. |

## Методы

| Имя | Описание |
| --- | --- |
| static [CreateAttachmentFromString](../../aspose.email/attachment/createattachmentfromstring/#createattachmentfromstring)(string, ContentType) | Создает вложение из строки с указанным типом содержимого. |
| static [CreateAttachmentFromString](../../aspose.email/attachment/createattachmentfromstring/#createattachmentfromstring_1)(string, string) | Создает текстовое вложение из строки. |
| static [CreateAttachmentFromString](../../aspose.email/attachment/createattachmentfromstring/#createattachmentfromstring_2)(string, string, Encoding, string) | Создает вложение из строки с указанной кодировкой и типом медиа. |
| [Dispose](../../aspose.email/attachmentbase/dispose/)() | Освобождает ресурсы, используемые частью, включая её поток содержимого. |
| virtual [Save](../../aspose.email/attachmentbase/save/)(Stream) | Сохраняет декодированное содержимое части в поток. |
| virtual [Save](../../aspose.email/attachmentbase/save/)(string) | Сохраняет декодированное содержимое части в файл. |

## Замечания

Используйте [`CreateAttachmentFromString`](./createattachmentfromstring/) для создания вложений из строкового содержимого. Добавьте вложения в [`Attachments`](../mailmessage/attachments/), чтобы включить их в сообщение.

## Примеры

В следующем примере показано, как добавить и удалить вложение из MailMessage.

[C#]

```csharp
// Создайте экземпляр класса MailMessage
var eml = new MailMessage {From = "sender@sender.com", To = "receiver@gmail.com"};

// Загрузите вложение
var attachment = new Attachment("1.txt");
eml.Attachments.Add(attachment);

// Удалите вложение из вашего MailMessage
eml.Attachments.Remove(attachment);
```

[Visual Basic]

```csharp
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

### См. также

* class [AttachmentBase](../attachmentbase/)
* interface [IAttachment](../iattachment/)
* interface [IPreferredTextEncodingProvider](../ipreferredtextencodingprovider/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


