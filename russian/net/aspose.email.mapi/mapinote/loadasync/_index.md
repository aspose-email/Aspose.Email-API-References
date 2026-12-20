---
title: "MapiNote.LoadAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiNote. Загружает MapiNote из указанного файла асинхронно"
type: docs
weight: 120
url: /ru/net/aspose.email.mapi/mapinote/loadasync/
---
## LoadAsync(string, CancellationToken) {#loadasync_1}

Загружает [`MapiNote`](../) из указанного файла асинхронно.

```csharp
public static Task<MapiNote> LoadAsync(string filePath, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу, который будет загружен. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Возвращает экземпляр [`MapiNote`](../), загруженный из указанного файла.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty`. |
| FileNotFoundException | Указанный файл не существует. |
| InvalidOperationException | Файл не содержит элемент заметки. |

### См. также

* class [MapiNote](../)
* namespace [Aspose.Email.Mapi](../../mapinote/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(Stream, CancellationToken) {#loadasync}

Загружает [`MapiNote`](../) из указанного потока асинхронно.

```csharp
public static Task<MapiNote> LoadAsync(Stream stream, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, который будет загружен. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Возвращает экземпляр [`MapiNote`](../), загруженный из указанного потока.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |
| InvalidOperationException | Поток не содержит элемент заметки. |

### См. также

* class [MapiNote](../)
* namespace [Aspose.Email.Mapi](../../mapinote/)
* assembly [Aspose.Email](../../../)


