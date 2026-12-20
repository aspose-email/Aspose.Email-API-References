---
title: "Класс MsgSaveOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.MsgSaveOptions. Параметры для сохранения MailMessage в формат Outlook MSG с ANSI или Unicode строками или в шаблон Outlook OFT"
type: docs
weight: 18260
url: /ru/net/aspose.email/msgsaveoptions/
---
## MsgSaveOptions class

Параметры для сохранения [`MailMessage`](../mailmessage/) в формат Outlook MSG, с ANSI или Unicode строками, или в шаблон Outlook (OFT).

```csharp
public class MsgSaveOptions : SaveOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MsgSaveOptions](msgsaveoptions/)(MailMessageSaveType) | Инициализирует новый экземпляр класса `MsgSaveOptions` для указанного формата. |

## Свойства

| Имя | Описание |
| --- | --- |
| [CustomProgressHandler](../../aspose.email/saveoptions/customprogresshandler/) { get; set; } | Получает или задает обработчик, вызываемый по мере выполнения сохранения. |
| [MailMessageSaveType](../../aspose.email/saveoptions/mailmessagesavetype/) { get; set; } | Получает или задает формат, в который сохраняются параметры. |
| [PreserveOriginalDates](../../aspose.email/msgsaveoptions/preserveoriginaldates/) { get; set; } | Получает или задает значение, указывающее, сохраняются ли даты сообщения. Когда `false`, даты создания и изменения устанавливаются временем сохранения. По умолчанию `true`. |

## Замечания

Получите готовые параметры из [`DefaultMsgUnicode`](../saveoptions/defaultmsgunicode/), [`DefaultMsg`](../saveoptions/defaultmsg/) или [`DefaultOft`](../saveoptions/defaultoft/).

## Примеры

В следующем примере показано, как сохранить в формате MSG с сохранёнными датами.

[C#]

```csharp
// Инициализируйте и загрузите существующий файл EML, указав MessageFormat
var eml = MailMessage.Load("Message.eml");

// Сохранить как msg с сохранёнными датами
var msgSaveOptions = new MsgSaveOptions(MailMessageSaveType.OutlookMessageFormatUnicode)
{
    PreserveOriginalDates = true
};

eml.Save("outTest_out.msg", msgSaveOptions);
```

[Visual Basic]

```csharp
' Initialize and Load an existing EML file by specifying the MessageFormat
Dim eml = MailMessage.Load("Message.eml")

' Save as msg with preserved dates
    Dim msgSaveOptions = New MsgSaveOptions(MailMessageSaveType.OutlookMessageFormatUnicode) With {
        .PreserveOriginalDates = True
    }

eml.Save("outTest_out.msg", msgSaveOptions)
```

### См. также

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


