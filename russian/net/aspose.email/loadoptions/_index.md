---
title: "Класс LoadOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.LoadOptions. Служит абстрактным базовым классом для параметров, специфичных для формата, при загрузке MailMessage из различных форматов электронной почты (EML, EMLX, HTML, MHTML и т.д.). Этот класс предоставляет общие свойства конфигурации, такие как кодировка текста, сохранение формата вложенных сообщений и обработка подписей."
type: docs
weight: 16540
url: /ru/net/aspose.email/loadoptions/
---
## LoadOptions class

Служит абстрактным базовым классом для параметров, специфичных для формата, при загрузке [`MailMessage`](../mailmessage/) из различных форматов электронной почты (EML, EMLX, HTML, MHTML и т.д.). Этот класс предоставляет общие свойства конфигурации, такие как кодировка текста, сохранение формата вложенных сообщений и обработка подписей.

```csharp
public abstract class LoadOptions
```

## Свойства

| Имя | Описание |
| --- | --- |
| [MessageFormat](../../aspose.email/loadoptions/messageformat/) { get; } | Возвращает формат, который загружает этот объект параметров, определяемый его классом: EML, MSG, MHTML, HTML и т.д. |
| [PreferredTextEncoding](../../aspose.email/loadoptions/preferredtextencoding/) { get; set; } | Получает или задает кодировку, используемую для темы и тела сообщения независимо от того, что указано в сообщении. По умолчанию `null`: используется объявленная кодировка. |
| [PreserveEmbeddedMessageFormat](../../aspose.email/loadoptions/preserveembeddedmessageformat/) { get; set; } | Получает или задает значение, указывающее, сохраняют ли вложенные сообщения свой оригинальный формат (EML или MSG) при загрузке. По умолчанию `false`. |
| [RemoveSignature](../../aspose.email/loadoptions/removesignature/) { get; set; } | Получает или задает значение, указывающее, удаляется ли цифровая подпись из подписанного сообщения во время загрузки. |

## Замечания

Этот класс предназначен для наследования конкретными классами, специфичными для формата, такими как [`EmlLoadOptions`](../emlloadoptions/), [`EmlxLoadOptions`](../emlxloadoptions/), и [`HtmlLoadOptions`](../htmlloadoptions/). Не создавайте экземпляр этого класса напрямую. Используйте подклассы, специфичные для формата, чтобы получить параметры загрузки, специфичные для формата.

### См. также

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


