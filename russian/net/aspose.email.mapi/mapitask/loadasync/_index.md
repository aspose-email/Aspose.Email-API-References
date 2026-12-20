---
title: "MapiTask.LoadAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "MapiTask метод. Загружает MapiTask из указанного файла асинхронно"
type: docs
weight: 280
url: /ru/net/aspose.email.mapi/mapitask/loadasync/
---
## LoadAsync(string, CancellationToken) {#loadasync_1}

Загружает [`MapiTask`](../) из указанного файла асинхронно.

```csharp
public static Task<MapiTask> LoadAsync(string filePath, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу, который будет загружен. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Возвращает экземпляр [`MapiTask`](../), загруженный из указанного файла.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty`. |
| FileNotFoundException | Указанный файл не существует. |

### См. также

* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(Stream, CancellationToken) {#loadasync}

Загружает [`MapiTask`](../) из указанного потока асинхронно.

```csharp
public static Task<MapiTask> LoadAsync(Stream stream, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, который будет загружен. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Возвращает экземпляр [`MapiTask`](../), загруженный из указанного потока.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |
| InvalidOperationException | Поток не содержит элемент задачи. |

### См. также

* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)


