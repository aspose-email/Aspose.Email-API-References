---
title: "Класс SaveOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.SaveOptions. Служит абстрактным базовым классом для параметров, специфичных для формата, при сохранении MailMessage в различные форматы электронной почты EML, EMLX, MSG, MHTML, HTML и т.д. Этот класс предоставляет общие свойства конфигурации, такие как пользовательские обработчики прогресса и настройка типа сохранения."
type: docs
weight: 18930
url: /ru/net/aspose.email/saveoptions/
---
## SaveOptions class

Служит абстрактным базовым классом для параметров, специфичных для формата, при сохранении [`MailMessage`](../mailmessage/) в различные форматы электронной почты (EML, EMLX, MSG, MHTML, HTML и т.д.). Этот класс предоставляет общие свойства конфигурации, такие как пользовательские обработчики прогресса и настройка типа сохранения.

```csharp
public abstract class SaveOptions
```

## Свойства

| Имя | Описание |
| --- | --- |
| [CustomProgressHandler](../../aspose.email/saveoptions/customprogresshandler/) { get; set; } | Получает или задает обработчик, вызываемый по мере выполнения сохранения. |
| [MailMessageSaveType](../../aspose.email/saveoptions/mailmessagesavetype/) { get; set; } | Получает или задает формат, в который сохраняются параметры. |
| static [DefaultEml](../../aspose.email/saveoptions/defaulteml/) { get; } | Получает новые параметры со значениями по умолчанию для сохранения в EML. |
| static [DefaultEmlx](../../aspose.email/saveoptions/defaultemlx/) { get; } | Получает новые параметры со значениями по умолчанию для сохранения в EMLX. |
| static [DefaultHtml](../../aspose.email/saveoptions/defaulthtml/) { get; } | Получает новые параметры со значениями по умолчанию для сохранения в HTML. |
| static [DefaultMhtml](../../aspose.email/saveoptions/defaultmhtml/) { get; } | Получает новые параметры со значениями по умолчанию для сохранения в MHTML. |
| static [DefaultMsg](../../aspose.email/saveoptions/defaultmsg/) { get; } | Получает новые параметры со значениями по умолчанию для сохранения в MSG с ANSI-строками. |
| static [DefaultMsgUnicode](../../aspose.email/saveoptions/defaultmsgunicode/) { get; } | Получает новые параметры со значениями по умолчанию для сохранения в MSG с Unicode-строками. |
| static [DefaultOft](../../aspose.email/saveoptions/defaultoft/) { get; } | Получает новые параметры со значениями по умолчанию для сохранения в шаблон Outlook (OFT). |

## Методы

| Имя | Описание |
| --- | --- |
| static [CreateSaveOptions](../../aspose.email/saveoptions/createsaveoptions/)(MailMessageSaveType) | Создаёт параметры сохранения класса, соответствующего указанному формату. |

## Замечания

Этот класс предназначен для наследования конкретными классами, специфичными для формата, такими как [`EmlSaveOptions`](../emlsaveoptions/), [`MsgSaveOptions`](../msgsaveoptions/), [`HtmlSaveOptions`](../htmlsaveoptions/) и [`MhtSaveOptions`](../mhtsaveoptions/). Не создавайте экземпляр этого класса напрямую. Используйте подклассы, специфичные для формата, или статические фабричные методы, такие как [`DefaultEml`](./defaulteml/), [`DefaultMsg`](./defaultmsg/), [`DefaultHtml`](./defaulthtml/) и т.д.

### См. также

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


