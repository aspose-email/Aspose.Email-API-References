---
title: "Класс AttachmentBase"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.AttachmentBase. Базовый класс вложений, альтернативных представлений и связанных ресурсов — части MIME с её содержимым и заголовками"
type: docs
weight: 340
url: /ru/net/aspose.email/attachmentbase/
---
## AttachmentBase class

Базовый класс вложений, альтернативных представлений и связанных ресурсов: часть MIME с её содержимым и заголовками.

```csharp
public abstract class AttachmentBase : IDisposable
```

## Свойства

| Имя | Описание |
| --- | --- |
| [ContentId](../../aspose.email/attachmentbase/contentid/) { get; set; } | Получает или задает идентификатор содержимого части, по которому HTML ссылается на неё с помощью URL `cid:`. |
| [ContentStream](../../aspose.email/attachmentbase/contentstream/) { get; set; } | Получает или задает поток, содержащий данные. |
| [ContentType](../../aspose.email/attachmentbase/contenttype/) { get; set; } | Получает или задает тип содержимого части: её тип медиа, имя и набор символов. |
| virtual [Headers](../../aspose.email/attachmentbase/headers/) { get; } | Получает MIME‑заголовки части. |
| [TransferEncoding](../../aspose.email/attachmentbase/transferencoding/) { get; set; } | Получает или задает способ кодирования содержимого для передачи, например Base64 или quoted-printable. |
| [UniqueId](../../aspose.email/attachmentbase/uniqueid/) { get; } | Получает идентификатор части, который остаётся неизменным в течение работы приложения. |

## Методы

| Имя | Описание |
| --- | --- |
| [Dispose](../../aspose.email/attachmentbase/dispose/)() | Освобождает ресурсы, используемые частью, включая её поток содержимого. |
| virtual [Save](../../aspose.email/attachmentbase/save/#save)(Stream) | Сохраняет декодированное содержимое части в поток. |
| virtual [Save](../../aspose.email/attachmentbase/save/#save_1)(string) | Сохраняет декодированное содержимое части в файл. |

### См. также

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


