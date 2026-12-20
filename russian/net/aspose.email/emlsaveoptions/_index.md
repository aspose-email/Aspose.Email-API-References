---
title: "Класс EmlSaveOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.EmlSaveOptions. Предоставляет параметры для управления тем, как экземпляры `MailMessage` сохраняются в форматах EML и EMLX. Этот класс позволяет настраивать поведение сохранения для таких функций, как сохранение формата вложенных сообщений, обработка TNEF, целостность подписанных сообщений и конфигурация шаблона границ."
type: docs
weight: 16150
url: /ru/net/aspose.email/emlsaveoptions/
---
## EmlSaveOptions class

Предоставляет параметры для управления тем, как экземпляры [`MailMessage`](../mailmessage/) сохраняются в форматах EML и EMLX. Этот класс позволяет настраивать поведение сохранения для таких функций, как сохранение формата вложенных сообщений, обработка TNEF, целостность подписанных сообщений и конфигурация шаблона границ.

```csharp
public class EmlSaveOptions : SaveOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [EmlSaveOptions](emlsaveoptions/)(MailMessageSaveType) | Инициализирует новый экземпляр класса `EmlSaveOptions` для указанного формата. |

## Свойства

| Имя | Описание |
| --- | --- |
| [BoundariesTemplate](../../aspose.email/emlsaveoptions/boundariestemplate/) { get; set; } | Получает или задает шаблон MIME‑границ сообщения; `null` (значение по умолчанию) использует сгенерированные границы. |
| [CheckBodyContentEncoding](../../aspose.email/emlsaveoptions/checkbodycontentencoding/) { get; set; } | Получает или задает значение, указывающее, проверяется ли кодировка тела HTML перед сохранением. По умолчанию `false`. |
| [CustomProgressHandler](../../aspose.email/saveoptions/customprogresshandler/) { get; set; } | Получает или задает обработчик, вызываемый по мере выполнения сохранения. |
| [FileCompatibilityMode](../../aspose.email/emlsaveoptions/filecompatibilitymode/) { get; set; } | Получает или задает преобразования, применяемые при сохранении, например повторное кодирование вложения TNEF. Значение по умолчанию — `FileCompatibilityMode.None`. |
| [MailMessageSaveType](../../aspose.email/saveoptions/mailmessagesavetype/) { get; set; } | Получает или задает формат, в который сохраняются параметры. |
| [PreserveEmbeddedMessageFormat](../../aspose.email/emlsaveoptions/preserveembeddedmessageformat/) { get; set; } | Получает или задает значение, указывающее, сохраняют ли вложенные сообщения свой исходный формат (MSG) вместо преобразования в EML. Значение по умолчанию — `false`. |
| [PreserveSignedContent](../../aspose.email/emlsaveoptions/preservesignedcontent/) { get; set; } | Получает или задает значение, указывающее, сохраняется ли подписанное сообщение точно так же, как оно было загружено, чтобы подпись оставалась действительной. По умолчанию `false`. |

## Замечания

Используйте этот класс с [`Save`](../mailmessage/save/) для указания пользовательских параметров сохранения. Наследуется от [`SaveOptions`](../saveoptions/) и добавляет специфичную для EML/EMLX конфигурацию через свойства, такие как [`PreserveEmbeddedMessageFormat`](./preserveembeddedmessageformat/), [`PreserveSignedContent`](./preservesignedcontent/) и [`BoundariesTemplate`](./boundariestemplate/).

## Примеры

В следующем примере показано, как загрузить и сохранить сообщение EML, сохраняя формат вложенного сообщения.

[C#]

```csharp
MailMessage mailMessage = MailMessage.Load("source.eml");
// Сохранить как eml с сохранённым форматом вложенного сообщения
EmlSaveOptions emlSaveOptions = new EmlSaveOptions(MailMessageSaveType.EmlFormat)
{
     PreserveEmbeddedMessageFormat = true
};
mailMessage.Save("target.eml", emlSaveOptions);
```

[Visual Basic]

```csharp
Dim mailMessage As MailMessage = MailMessage.Load("source.eml")

' Save as eml with preserved embedded message format
Dim emlSaveOptions As EmlSaveOptions = New EmlSaveOptions(MailMessageSaveType.EmlFormat) With {
       .PreserveEmbeddedMessageFormat = True
       }
		}
mailMessage.Save("target.eml", emlSaveOptions)
```

### См. также

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


