---
title: "Класс MhtmlLoadOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.MhtmlLoadOptions. Предоставляет параметры для управления тем, как экземпляры MailMessage загружаются из формата MHTML. Этот класс позволяет настраивать поведение загрузки файлов MHTML (MIME HTML), особенно при обработке вложений TNEF, которые могут быть встроены в сообщение."
type: docs
weight: 18120
url: /ru/net/aspose.email/mhtmlloadoptions/
---
## MhtmlLoadOptions class

Предоставляет параметры для управления тем, как экземпляры [`MailMessage`](../mailmessage/) загружаются из формата MHTML. Этот класс позволяет настраивать поведение загрузки файлов MHTML (MIME HTML), особенно при обработке вложений TNEF, которые могут быть встроены в сообщение.

```csharp
public class MhtmlLoadOptions : LoadOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MhtmlLoadOptions](mhtmlloadoptions/)() | Инициализирует новый экземпляр класса `MhtmlLoadOptions` с параметрами по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [MessageFormat](../../aspose.email/loadoptions/messageformat/) { get; } | Возвращает формат, который загружает этот объект параметров, определяемый его классом: EML, MSG, MHTML, HTML и т.д. |
| [PreferredTextEncoding](../../aspose.email/loadoptions/preferredtextencoding/) { get; set; } | Получает или задает кодировку, используемую для темы и тела сообщения независимо от того, что указано в сообщении. По умолчанию `null`: используется объявленная кодировка. |
| [PreserveEmbeddedMessageFormat](../../aspose.email/loadoptions/preserveembeddedmessageformat/) { get; set; } | Получает или задает значение, указывающее, сохраняют ли вложенные сообщения свой оригинальный формат (EML или MSG) при загрузке. По умолчанию `false`. |
| [PreserveTnefAttachments](../../aspose.email/mhtmlloadoptions/preservetnefattachments/) { get; set; } | Получает или задает значение, указывающее, сохраняется ли вложение TNEF (winmail.dat) в исходном виде вместо декодирования в его файлы. Значение по умолчанию — `false`. |
| [RemoveSignature](../../aspose.email/loadoptions/removesignature/) { get; set; } | Получает или задает значение, указывающее, удаляется ли цифровая подпись из подписанного сообщения во время загрузки. |

## Замечания

Используйте этот класс с [`Load`](../mailmessage/load/) для загрузки файлов MHTML и управления обработкой вложений TNEF. MHTML — это формат архива веб‑страницы, который объединяет HTML‑содержимое и встроенные ресурсы в один файл. Свойство [`PreserveTnefAttachments`](./preservetnefattachments/) определяет, декодировать ли вложения TNEF (winmail.dat) или сохранять их как есть.

### См. также

* class [LoadOptions](../loadoptions/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


