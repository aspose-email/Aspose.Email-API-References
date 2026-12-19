---
title: "Класс Aspose::Email::EmlLoadOptions"
linktitle: "EmlLoadOptions"
articleTitle: "EmlLoadOptions"
second_title: "Aspose.Email for C++"
description: "Позволяет указать дополнительные параметры при загрузке MailMessage из формата Eml."
type: docs
weight: 10
url: /ru/cpp/aspose.email/emlloadoptions/
---

## EmlLoadOptions class

**Inherits:** Aspose::Email::LoadOptions

Позволяет указать дополнительные параметры при загрузке MailMessage из формата Eml.

Следующий пример показывает, как преобразовать EML в MSG.

```csharp
// Инициализировать EmlLoadOptions
    var emlLoadOptions = new EmlLoadOptions()
       {
 PreserveTnefAttachments = true,
               PreserveEmbeddedMessageFormat = true
       };
 
 // Инициализировать MailMessage с EmlLoadOptions
 using (MailMessage message = MailMessage.Load("TestEml.eml", emlLoadOptions))
    {
 // Преобразовать EML в MSG
        message.Save("output.msg", SaveOptions.DefaultMsg);
    }
```

```vb
' Initialize EmlLoadOptions
Dim emlLoadOptions = New EmlLoadOptions() With
{
         .PreserveTnefAttachments = True,
         .PreserveEmbeddedMessageFormat = True
   }
 
' Initialize MailMessage with EmlLoadOptions
Using message As MailMessage = MailMessage.Load("TestEml.eml", emlLoadOptions)
 ' Convert EML to MSG
    message.Save("output.msg", SaveOptions.DefaultMsg)
End Using
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [EmlLoadOptions](./emlloadoptions/) | Инициализирует новый экземпляр этого класса, который можно использовать для загрузки MailMessage из формата Eml. |

## Методы

| Имя | Описание |
| --- | --- |
| [get_PreserveTnefAttachments](./get_preservetnefattachments/) | Управляет поведением загрузки вложений TNEF. По умолчанию значение равно false. |
| [set_PreserveTnefAttachments](./set_preservetnefattachments/) | Управляет поведением загрузки вложений TNEF. По умолчанию значение равно false. |

