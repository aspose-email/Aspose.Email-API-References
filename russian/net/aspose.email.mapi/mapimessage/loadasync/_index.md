---
title: "MapiMessage.LoadAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiMessage. Асинхронно загружает MapiMessage из указанного файла"
type: docs
weight: 480
url: /ru/net/aspose.email.mapi/mapimessage/loadasync/
---
## LoadAsync(string, CancellationToken) {#loadasync_3}

Асинхронно загружает [`MapiMessage`](../) из указанного файла.

```csharp
public static Task<MapiMessage> LoadAsync(string fileName, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Имя файла, из которого загружается сообщение. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Возвращает экземпляр [`MapiMessage`](../), загруженный из указанного файла.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *fileName* равно `null` или `empty`. |
| FileNotFoundException | Указанный файл не существует. |

### См. также

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(Stream, CancellationToken) {#loadasync_1}

Асинхронно загружает [`MapiMessage`](../) из указанного потока.

```csharp
public static Task<MapiMessage> LoadAsync(Stream stream, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, из которого загружается сообщение. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Возвращает экземпляр [`MapiMessage`](../), загруженный из указанного потока.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |

### См. также

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(string, LoadOptions, CancellationToken) {#loadasync_2}

Асинхронно загружает [`MapiMessage`](../) из указанного файла с указанными параметрами.

```csharp
public static Task<MapiMessage> LoadAsync(string fileName, LoadOptions options, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Имя файла, из которого загружается сообщение. |
| options | LoadOptions | Параметры загрузки сообщения. Если `null`, формат определяется из данных: MSG загружается с помощью [`MsgLoadOptions`](../../../aspose.email/msgloadoptions/), остальные — с помощью [`EmlLoadOptions`](../../../aspose.email/emlloadoptions/). |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Возвращает экземпляр [`MapiMessage`](../), загруженный из указанного файла.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *fileName* равно `null` или `empty`. |
| FileNotFoundException | Указанный файл не существует. |

### См. также

* class [LoadOptions](../../../aspose.email/loadoptions/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(Stream, LoadOptions, CancellationToken) {#loadasync}

Асинхронно загружает [`MapiMessage`](../) из указанного потока с указанными параметрами.

```csharp
public static Task<MapiMessage> LoadAsync(Stream stream, LoadOptions options, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, из которого загружается сообщение. |
| options | LoadOptions | Параметры загрузки сообщения. Если `null`, формат определяется из данных: MSG загружается с помощью [`MsgLoadOptions`](../../../aspose.email/msgloadoptions/), остальные — с помощью [`EmlLoadOptions`](../../../aspose.email/emlloadoptions/). |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Возвращает экземпляр [`MapiMessage`](../), загруженный из указанного потока.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |

### См. также

* class [LoadOptions](../../../aspose.email/loadoptions/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


