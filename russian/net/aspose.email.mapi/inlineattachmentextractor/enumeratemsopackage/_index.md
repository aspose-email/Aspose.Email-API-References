---
title: "InlineAttachmentExtractor.EnumerateMsoPackage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод InlineAttachmentExtractor. Читает пакет MSO и возвращает содержащиеся в нём файлы"
type: docs
weight: 10
url: /ru/net/aspose.email.mapi/inlineattachmentextractor/enumeratemsopackage/
---
## InlineAttachmentExtractor.EnumerateMsoPackage method

Читает пакет MSO и возвращает содержащиеся в нём файлы.

```csharp
public static IDictionary<string, byte[]> EnumerateMsoPackage(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Содержимое пакета, например вложение `oledata.mso`. |

### Возвращаемое значение

Файлы пакета: ключ — это идентификатор файла, который используется в теле сообщения для ссылки на него, а значение — его содержимое.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| InvalidDataException | *stream* не содержит действительного пакета MSO. |

## Замечания

В режиме оценки извлекается только первый файл пакета.

### См. также

* class [InlineAttachmentExtractor](../)
* namespace [Aspose.Email.Mapi](../../inlineattachmentextractor/)
* assembly [Aspose.Email](../../../)


