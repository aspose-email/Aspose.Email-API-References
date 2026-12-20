---
title: "MapiAttachmentCollection.Add"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiAttachmentCollection. Прикрепляет сообщение как вложенное сообщение"
type: docs
weight: 20
url: /ru/net/aspose.email.mapi/mapiattachmentcollection/add/
---
## Add(string, MapiMessage) {#add}

Прикрепляет сообщение как вложенное сообщение.

```csharp
public MapiAttachment Add(string name, MapiMessage msg)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | String | Имя вложения. |
| msg | MapiMessage | Сообщение для вложения. |

### Возвращаемое значение

Новый [`MapiAttachment`](../../mapiattachment/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *msg* равен `null`. |

### См. также

* class [MapiAttachment](../../mapiattachment/)
* class [MapiMessage](../../mapimessage/)
* class [MapiAttachmentCollection](../)
* namespace [Aspose.Email.Mapi](../../mapiattachmentcollection/)
* assembly [Aspose.Email](../../../)

---

## Add(string, byte[]) {#add_2}

Добавляет файловое вложение с содержимым в памяти.

```csharp
public MapiAttachment Add(string name, byte[] data)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | String | Имя файла вложения. |
| данные | Byte[] | Содержимое файла. |

### Возвращаемое значение

Новый [`MapiAttachment`](../../mapiattachment/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *name* равно `null` или пусто. |
| ArgumentNullException | *data* равно `null`. |

### См. также

* class [MapiAttachment](../../mapiattachment/)
* class [MapiAttachmentCollection](../)
* namespace [Aspose.Email.Mapi](../../mapiattachmentcollection/)
* assembly [Aspose.Email](../../../)

---

## Add(string, Stream) {#add_3}

Добавляет новое вложение, содержимое которого читается из потока.

```csharp
public MapiAttachment Add(string name, Stream content)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | String | Имя файла вложения. |
| content | Stream | Содержимое вложения. Поток должен поддерживать поиск и быть читаемым. Содержимое берётся из текущей позиции потока до его конца, и диапазон фиксируется в момент вызова. Поток должен оставаться открытым, пока сообщение не будет сохранено или содержимое вложения не будет запрошено, при этом владелец остаётся у вызывающего. |

### Возвращаемое значение

Новый [`MapiAttachment`](../../mapiattachment/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Выбрасывается, если имя равно null или пустое, либо содержимое равно null. |
| ArgumentException | Выбрасывается, если поток содержимого не поддерживает поиск или не читаем. |

## Замечания

Содержимое не копируется в память: оно читается из потока по запросу, когда сообщение сохраняется или когда запрашивается содержимое вложения. Изменение содержимого потока между этим вызовом и чтением вложения приводит к неопределённым результатам.

В отличие от [`Attachment`](../../../aspose.email/attachment/), который считывает MIME‑содержимое один раз в собственное хранилище и поэтому допускает потоки только для чтения вперёд, этот метод требует поток с поддержкой поиска: содержимое читается заново при каждом сохранении, и его длина должна быть известна заранее.

### См. также

* class [MapiAttachment](../../mapiattachment/)
* class [MapiAttachmentCollection](../)
* namespace [Aspose.Email.Mapi](../../mapiattachmentcollection/)
* assembly [Aspose.Email](../../../)

---

## Add(string, Stream, bool) {#add_4}

Добавляет новое вложение, содержимое которого читается из потока.

```csharp
public MapiAttachment Add(string name, Stream content, bool leaveStreamOpen)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | String | Имя файла вложения. |
| content | Stream | Содержимое вложения. Поток должен поддерживать поиск и быть читаемым. Содержимое берётся из текущей позиции потока до его конца, и диапазон фиксируется в момент вызова. Поток должен оставаться открытым, пока сообщение не будет сохранено или содержимое вложения не будет запрошено. |
| leaveStreamOpen | Boolean | Когда `false`, поток освобождается вместе с владельцем сообщения, поэтому сообщение должно быть освобождено. Когда `true`, владелец остаётся у вызывающего. |

### Возвращаемое значение

Новый [`MapiAttachment`](../../mapiattachment/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Выбрасывается, если имя равно null или пустое, либо содержимое равно null. |
| ArgumentException | Выбрасывается, если поток содержимого не поддерживает поиск или не читаем. |

### См. также

* class [MapiAttachment](../../mapiattachment/)
* class [MapiAttachmentCollection](../)
* namespace [Aspose.Email.Mapi](../../mapiattachmentcollection/)
* assembly [Aspose.Email](../../../)

---

## Add(string, ReferenceAttachmentOptions) {#add_1}

Добавляет ссылочное вложение в коллекцию, используя указанное имя и параметры конфигурации.

```csharp
public MapiAttachment Add(string name, ReferenceAttachmentOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | String | Имя вложения, отображаемое в сообщении. |
| options | ReferenceAttachmentOptions | Экземпляр [`ReferenceAttachmentOptions`](../../referenceattachmentoptions/), содержащий параметры конфигурации для ссылочного вложения, такие как общая ссылка, URL и имя провайдера. |

### Возвращаемое значение

Новый [`MapiAttachment`](../../mapiattachment/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Выбрасывается, если *options* равно `null`. |

## Замечания

Этот метод добавляет ссылочное вложение к сообщению и применяет дополнительные свойства на основе предоставленного объекта [`ReferenceAttachmentOptions`](../../referenceattachmentoptions/). Дополнительные свойства включают тип разрешения, оригинальный тип разрешения, индикатор папки, URL конечной точки провайдера, URL предварительного просмотра и URL миниатюры.

## Примеры

В следующем примере показано, как использовать этот метод в C#:

[C#]

```csharp
var options = new ReferenceAttachmentOptions(
    "https://drive.google.com/file/d/1HJ-M3F2qq1oRrTZ2GZhUdErJNy2CT3DF/",
    "https://drive.google.com/drive/my-drive",
    "GoogleDrive"
)
{
    PermissionType = AttachmentPermissionType.AnyoneCanEdit,
    OriginalPermissionType = 0,
    IsFolder = false
};

msg.Attachments.Add("Document.pdf", options);
```

В следующем примере показано, как использовать этот метод в Visual Basic:

[Visual Basic]

```csharp
Dim options As New ReferenceAttachmentOptions(
    "https://drive.google.com/file/d/1HJ-M3F2qq1oRrTZ2GZhUdErJNy2CT3DF/",
    "https://drive.google.com/drive/my-drive",
    "GoogleDrive"
)
options.PermissionType = AttachmentPermissionType.AnyoneCanEdit
options.OriginalPermissionType = 0
options.IsFolder = False

msg.Attachments.Add("Document.pdf", options)
```

### См. также

* class [MapiAttachment](../../mapiattachment/)
* class [ReferenceAttachmentOptions](../../referenceattachmentoptions/)
* class [MapiAttachmentCollection](../)
* namespace [Aspose.Email.Mapi](../../mapiattachmentcollection/)
* assembly [Aspose.Email](../../../)

---

## Add(MapiAttachment) {#add_5}

Добавляет существующее вложение в конец коллекции.

```csharp
public void Add(MapiAttachment item)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| элемент | MapiAttachment | Вложение для добавления. |

### См. также

* class [MapiAttachment](../../mapiattachment/)
* class [MapiAttachmentCollection](../)
* namespace [Aspose.Email.Mapi](../../mapiattachmentcollection/)
* assembly [Aspose.Email](../../../)


