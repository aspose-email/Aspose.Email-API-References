---
title: "Класс EmlxLoadOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.EmlxLoadOptions. Предоставляет параметры для управления тем, как экземпляры MailMessage загружаются из формата EMLX. Этот класс наследуется от LoadOptions и специально разработан для формата файлов Apple Mail EMLX."
type: docs
weight: 16190
url: /ru/net/aspose.email/emlxloadoptions/
---
## EmlxLoadOptions class

Предоставляет параметры для управления тем, как экземпляры [`MailMessage`](../mailmessage/) загружаются из формата EMLX. Этот класс наследуется от [`LoadOptions`](../loadoptions/) и специально разработан для формата файлов Apple Mail EMLX.

```csharp
public class EmlxLoadOptions : LoadOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [EmlxLoadOptions](emlxloadoptions/)() | Инициализирует новый экземпляр класса `EmlxLoadOptions` с параметрами по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [MessageFormat](../../aspose.email/loadoptions/messageformat/) { get; } | Возвращает формат, который загружает этот объект параметров, определяемый его классом: EML, MSG, MHTML, HTML и т.д. |
| [PreferredTextEncoding](../../aspose.email/loadoptions/preferredtextencoding/) { get; set; } | Получает или задает кодировку, используемую для темы и тела сообщения независимо от того, что указано в сообщении. По умолчанию `null`: используется объявленная кодировка. |
| [PreserveEmbeddedMessageFormat](../../aspose.email/loadoptions/preserveembeddedmessageformat/) { get; set; } | Получает или задает значение, указывающее, сохраняют ли вложенные сообщения свой оригинальный формат (EML или MSG) при загрузке. По умолчанию `false`. |
| [RemoveSignature](../../aspose.email/loadoptions/removesignature/) { get; set; } | Получает или задает значение, указывающее, удаляется ли цифровая подпись из подписанного сообщения во время загрузки. |

## Замечания

Используйте этот класс с [`Load`](../mailmessage/load/) для загрузки файлов Apple Mail EMLX. Формат EMLX используется Apple Mail на устройствах macOS и iOS.

### См. также

* class [LoadOptions](../loadoptions/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


