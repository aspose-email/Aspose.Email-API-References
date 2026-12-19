---
title: "Aspose::Email::MhtSaveOptions класс"
linktitle: "MhtSaveOptions"
articleTitle: "MhtSaveOptions"
second_title: "Aspose.Email for C++"
description: "Позволяет указать дополнительные параметры при сохранении MailMessage в формат Mhtml."
type: docs
weight: 10
url: /ru/cpp/aspose.email/mhtsaveoptions/
---

## MhtSaveOptions class

**Inherits:** Aspose::Email::HeadersFormattingOptions

Позволяет указать дополнительные параметры при сохранении MailMessage в формат Mhtml.

Следующий пример показывает, как сохранить MailMessage в формате MHTML.

```csharp
var eml = MailMessage.Load("Message.eml");
eml.Save("target.mthml", SaveOptions.DefaultMhtml);
```

```vb
Dim eml = MailMessage.Load("Message.eml")
eml.Save("target.mthml", SaveOptions.DefaultMhtml)
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MhtSaveOptions](./mhtsaveoptions/) | Инициализирует новый экземпляр этого класса, который можно использовать для сохранения MailMessage в формате Mhtml. |

## Методы

| Имя | Описание |
| --- | --- |
| [get_CheckBodyContentEncoding](./get_checkbodycontentencoding/) | Определяет, нужно ли проверять кодировку содержимого тела сообщения при сохранении. По умолчанию значение равно false. |
| [get_MhtFormatOptions](./get_mhtformatoptions/) | Defines additional options when saving in MHTML format. Default value is MhtFormatOptions.WriteHeader | MhtFormatOptions.WriteOutlineAttachments. |
| [get_PreserveOriginalBoundaries](./get_preserveoriginalboundaries/) | Определяет, нужно ли сохранять оригинальные границы в письме при сохранении или нет. |
| [get_PreserveOriginalDate](./get_preserveoriginaldate/) | Определяет, нужно ли сохранять оригинальную дату в письме при сохранении или нет. Значение по умолчанию — true. |
| [get_SaveAllHeaders](./get_saveallheaders/) | Определяет, нужно ли сохранять все заголовки в выходном mhtml или нет. Значение по умолчанию — false. |
| [get_SaveAttachments](./get_saveattachments/) | Возвращает значение, указывающее, сохранять ли вложения. |
| [get_SavedHeaders](./get_savedheaders/) | Возвращает список заголовков, которые будут присутствовать в сохранённом содержимом mhtml. Значение по умолчанию — пустой список. |
| [get_SkipInlineImages](./get_skipinlineimages/) | Определяет, следует ли пропускать ссылки на изображения при сохранении в mhtml или нет. Значение по умолчанию — false. |
| [set_CheckBodyContentEncoding](./set_checkbodycontentencoding/) | Определяет, нужно ли проверять кодировку содержимого тела сообщения при сохранении. По умолчанию значение равно false. |
| [set_MhtFormatOptions](./set_mhtformatoptions/) | Defines additional options when saving in MHTML format. Default value is MhtFormatOptions.WriteHeader | MhtFormatOptions.WriteOutlineAttachments. |
| [set_PreserveOriginalBoundaries](./set_preserveoriginalboundaries/) | Определяет, нужно ли сохранять оригинальные границы в письме при сохранении или нет. |
| [set_PreserveOriginalDate](./set_preserveoriginaldate/) | Определяет, нужно ли сохранять оригинальную дату в письме при сохранении или нет. Значение по умолчанию — true. |
| [set_SaveAllHeaders](./set_saveallheaders/) | Определяет, нужно ли сохранять все заголовки в выходном mhtml или нет. Значение по умолчанию — false. |
| [set_SaveAttachments](./set_saveattachments/) | Устанавливает значение, указывающее, сохранять ли вложения. |
| [set_SkipInlineImages](./set_skipinlineimages/) | Определяет, следует ли пропускать ссылки на изображения при сохранении в mhtml или нет. Значение по умолчанию — false. |

