---
title: "Класс ReferenceAttachment"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.ReferenceAttachment класс. Вложение, представляющее собой ссылку на файл в облачном хранилище, таком как OneDrive, вместо самого файла"
type: docs
weight: 18890
url: /ru/net/aspose.email/referenceattachment/
---
## ReferenceAttachment class

Вложение, представляющее собой ссылку на файл в облачном хранилище, например OneDrive, вместо самого файла.

```csharp
public class ReferenceAttachment : Attachment
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ReferenceAttachment](referenceattachment/#constructor)() | Инициализирует новый экземпляр `ReferenceAttachment`. |
| [ReferenceAttachment](referenceattachment/#constructor_1)(string) | Инициализирует новый экземпляр класса `ReferenceAttachment` с URL файла. |
| [ReferenceAttachment](referenceattachment/#constructor_2)(Uri) | Инициализирует новый экземпляр класса `ReferenceAttachment` с URL файла. |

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
| [PermissionType](../../aspose.email/referenceattachment/permissiontype/) { get; set; } | Получает или задает, кто может просматривать или редактировать связанный файл. |
| [PreferredTextEncoding](../../aspose.email/attachment/preferredtextencoding/) { get; set; } | Получает или задает кодировку, используемую для текста вложения, когда другая кодировка не указана. |
| [ProviderType](../../aspose.email/referenceattachment/providertype/) { get; set; } | Получает или задает облачную службу хранения, в которой находится файл. |
| [TransferEncoding](../../aspose.email/attachmentbase/transferencoding/) { get; set; } | Получает или задает способ кодирования содержимого для передачи, например Base64 или quoted-printable. |
| [UniqueId](../../aspose.email/attachmentbase/uniqueid/) { get; } | Получает идентификатор части, который остаётся неизменным в течение работы приложения. |
| [Uri](../../aspose.email/referenceattachment/uri/) { get; set; } | Получает или задает URL файла. |

## Методы

| Имя | Описание |
| --- | --- |
| [Dispose](../../aspose.email/attachmentbase/dispose/)() | Освобождает ресурсы, используемые частью, включая её поток содержимого. |
| virtual [Save](../../aspose.email/attachmentbase/save/)(Stream) | Сохраняет декодированное содержимое части в поток. |
| virtual [Save](../../aspose.email/attachmentbase/save/)(string) | Сохраняет декодированное содержимое части в файл. |

### См. также

* class [Attachment](../attachment/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


