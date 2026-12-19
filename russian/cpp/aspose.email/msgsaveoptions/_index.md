---
title: "класс Aspose::Email::MsgSaveOptions"
linktitle: "MsgSaveOptions"
articleTitle: "MsgSaveOptions"
second_title: "Aspose.Email for C++"
description: "Этот класс позволяет пользователю указывать дополнительные параметры при сохранении MailMessage в форматах Msg(ASCII) и Msg(Unicode)."
type: docs
weight: 10
url: /ru/cpp/aspose.email/msgsaveoptions/
---

## MsgSaveOptions class

**Inherits:** Aspose::Email::SaveOptions

Этот класс позволяет пользователю указывать дополнительные параметры при сохранении MailMessage в форматах Msg(ASCII) и Msg(Unicode).

В следующем примере показано, как сохранить в формате MSG с сохранёнными датами.

```csharp
// Инициализировать и загрузить существующий файл EML, указав MessageFormat
var eml = MailMessage.Load("Message.eml");
 
// Сохранить как msg с сохранёнными датами
var msgSaveOptions = new MsgSaveOptions(MailMessageSaveType.OutlookMessageFormatUnicode)
{
    PreserveOriginalDates = true
};
 
eml.Save("outTest_out.msg", msgSaveOptions);
```

```vb
' Initialize and Load an existing EML file by specifying the MessageFormat
Dim eml = MailMessage.Load("Message.eml")
 
' Save as msg with preserved dates
    Dim msgSaveOptions = New MsgSaveOptions(MailMessageSaveType.OutlookMessageFormatUnicode) With {
        .PreserveOriginalDates = True
    }
 
eml.Save("outTest_out.msg", msgSaveOptions)
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MsgSaveOptions](./msgsaveoptions/) | Инициализирует новый экземпляр этого класса, который может использоваться для сохранения MailMessage в форматах Msg(ASCII) и Msg(Unicode). |

## Методы

| Имя | Описание |
| --- | --- |
| [get_PreserveOriginalDates](./get_preserveoriginaldates/) | Получает значение, указывающее, необходимо ли генерировать новые даты сохранения и изменения при сохранении сообщения. По умолчанию значение равно true, что означает, что даты создания и изменения не будут установлены в DateTime.Now. |
| [get_PreserveSignature](./get_preservesignature/) | Установите в true, если подпись должна быть сохранена. |
| [get_SaveAsTemplate](./get_saveastemplate/) | Установите значение true, если необходимо сохранить как шаблон файла Outlook (формат OFT). |
| [set_PreserveOriginalDates](./set_preserveoriginaldates/) | Устанавливает значение, указывающее, необходимо ли генерировать новые даты сохранения и изменения при сохранении сообщения. По умолчанию значение равно true, что означает, что даты создания и изменения не будут установлены в DateTime.Now. |
| [set_PreserveSignature](./set_preservesignature/) | Установите в true, если подпись должна быть сохранена. |
| [set_SaveAsTemplate](./set_saveastemplate/) | Установите значение true, если необходимо сохранить как шаблон файла Outlook (формат OFT). |

