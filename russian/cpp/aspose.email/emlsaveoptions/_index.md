---
title: "Aspose::Email::EmlSaveOptions class"
linktitle: "EmlSaveOptions"
articleTitle: "EmlSaveOptions"
second_title: "Aspose.Email for C++"
description: "Позволяет указать дополнительные параметры при сохранении MailMessage в форматах Eml и Emlx."
type: docs
weight: 10
url: /ru/cpp/aspose.email/emlsaveoptions/
---

## EmlSaveOptions class

**Inherits:** Aspose::Email::SaveOptions

Позволяет указать дополнительные параметры при сохранении MailMessage в форматах Eml и Emlx.

В следующем примере показано, как загрузить и сохранить сообщение EML, сохраняя встроенный формат сообщения.

```csharp
MailMessage mailMessage = MailMessage.Load("source.eml");
// Сохранить как eml с сохранённым встроенным форматом сообщения
EmlSaveOptions emlSaveOptions = new EmlSaveOptions(MailMessageSaveType.EmlFormat)
{
     PreserveEmbeddedMessageFormat = true
};
    mailMessage.Save("target.eml", emlSaveOptions);
```

```vb
Dim mailMessage As MailMessage = MailMessage.Load("source.eml")
 
' Save as eml with preserved embedded message format
Dim emlSaveOptions As EmlSaveOptions = New EmlSaveOptions(MailMessageSaveType.EmlFormat) With {
   .PreserveEmbeddedMessageFormat = True
   }
        }
mailMessage.Save("target.eml", emlSaveOptions)
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [EmlSaveOptions](./emlsaveoptions/) | Инициализирует новый экземпляр этого класса, который можно использовать для сохранения MailMessage в форматах Eml и Emlx. |

## Методы

| Имя | Описание |
| --- | --- |
| [get_BoundariesTemplate](./get_boundariestemplate/) | Получает шаблон границы сообщения. Значение по умолчанию — null. |
| [get_CheckBodyContentEncoding](./get_checkbodycontentencoding/) | Определяет, нужно ли проверять кодировку содержимого тела сообщения при сохранении. По умолчанию значение равно false. |
| [get_FileCompatibilityMode](./get_filecompatibilitymode/) | Определяет внутренние преобразования, которые необходимо выполнить при сохранении сообщения. Значение по умолчанию — FileCompatibilityMode.None. |
| [get_PreserveEmbeddedMessageFormat](./get_preserveembeddedmessageformat/) | Получает значение, указывающее, необходимо ли сохранять формат MSG вложенного сообщения при преобразовании в MailMessage. По умолчанию значение равно false. |
| [get_PreserveSignedContent](./get_preservesignedcontent/) | Получает значение, указывающее, необходимо ли сохранять подписанное сообщение без изменения содержимого, чтобы обеспечить правильную структуру цифровой подписи. По умолчанию значение — false. |
| [set_BoundariesTemplate](./set_boundariestemplate/) | Устанавливает шаблон границы сообщения. Значение по умолчанию — null. |
| [set_CheckBodyContentEncoding](./set_checkbodycontentencoding/) | Определяет, нужно ли проверять кодировку содержимого тела сообщения при сохранении. По умолчанию значение равно false. |
| [set_FileCompatibilityMode](./set_filecompatibilitymode/) | Определяет внутренние преобразования, которые необходимо выполнить при сохранении сообщения. Значение по умолчанию — FileCompatibilityMode.None. |
| [set_PreserveEmbeddedMessageFormat](./set_preserveembeddedmessageformat/) | Устанавливает значение, указывающее, необходимо ли сохранять формат MSG вложенного сообщения при конвертации в MailMessage. По умолчанию значение равно false. |
| [set_PreserveSignedContent](./set_preservesignedcontent/) | Устанавливает значение, указывающее, необходимо ли сохранять подписанное сообщение без изменения содержимого, чтобы обеспечить правильную структуру цифровой подписи. По умолчанию значение — false. |

