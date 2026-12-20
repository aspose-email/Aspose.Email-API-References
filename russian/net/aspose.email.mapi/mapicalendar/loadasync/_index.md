---
title: "MapiCalendar.LoadAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiCalendar. Асинхронно загружает MapiCalendar из указанного файла."
type: docs
weight: 300
url: /ru/net/aspose.email.mapi/mapicalendar/loadasync/
---
## LoadAsync(string, CancellationToken) {#loadasync_1}

Загружает [`MapiCalendar`](../) из указанного файла асинхронно.

```csharp
public static Task<MapiCalendar> LoadAsync(string filePath, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу, который будет загружен. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Возвращает экземпляр [`MapiCalendar`](../), загруженный из указанного файла.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty`. |
| FileNotFoundException | Указанный файл не существует. |

### См. также

* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(Stream, CancellationToken) {#loadasync}

Загружает [`MapiCalendar`](../) из указанного потока асинхронно.

```csharp
public static Task<MapiCalendar> LoadAsync(Stream stream, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, который будет загружен. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Возвращает экземпляр [`MapiCalendar`](../), загруженный из указанного потока.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |
| InvalidOperationException | Поток не содержит элемент календаря. |

### См. также

* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)


