---
title: "MapiAttachmentCollection.AddFile"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiAttachmentCollection. Добавляет новое вложение, считывая его содержимое из файла. Имя файла используется как отображаемое имя вложения"
type: docs
weight: 30
url: /ru/net/aspose.email.mapi/mapiattachmentcollection/addfile/
---
## AddFile(string) {#addfile}

Добавляет новое вложение, считывая его содержимое из файла. Имя файла используется как отображаемое имя вложения.

```csharp
public MapiAttachment AddFile(string filePath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу для вложения. |

### Возвращаемое значение

Новый [`MapiAttachment`](../../mapiattachment/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Выбрасывается, если путь к файлу равен null или пустой. |

## Замечания

Файл открывается для чтения и остаётся открытым, пока не будет освобождён владелец сообщения, поэтому сообщение должно быть освобождено. Содержимое никогда полностью не копируется в память, что делает этот способ подходящим для вложения больших файлов.

### См. также

* class [MapiAttachment](../../mapiattachment/)
* class [MapiAttachmentCollection](../)
* namespace [Aspose.Email.Mapi](../../mapiattachmentcollection/)
* assembly [Aspose.Email](../../../)

---

## AddFile(string, string) {#addfile_1}

Добавляет новое вложение, считывая его содержимое из файла.

```csharp
public MapiAttachment AddFile(string filePath, string displayName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу для вложения. |
| displayName | String | Имя вложения, отображаемое в сообщении. |

### Возвращаемое значение

Новый [`MapiAttachment`](../../mapiattachment/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Выбрасывается, если путь к файлу равен null или пустой. |

## Замечания

Файл открывается для чтения и остаётся открытым, пока не будет освобождён владелец сообщения, поэтому сообщение должно быть освобождено.

### См. также

* class [MapiAttachment](../../mapiattachment/)
* class [MapiAttachmentCollection](../)
* namespace [Aspose.Email.Mapi](../../mapiattachmentcollection/)
* assembly [Aspose.Email](../../../)


