---
title: "MapiJournal.LoadAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiJournal. Асинхронно загружает MapiJournal из указанного файла."
type: docs
weight: 130
url: /ru/net/aspose.email.mapi/mapijournal/loadasync/
---
## LoadAsync(string, CancellationToken) {#loadasync_1}

Асинхронно загружает [`MapiJournal`](../) из указанного файла.

```csharp
public static Task<MapiJournal> LoadAsync(string filePath, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу, который будет загружен. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Возвращает экземпляр [`MapiJournal`](../), загруженный из указанного файла.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty`. |
| FileNotFoundException | Указанный файл не существует. |
| InvalidOperationException | Файл не содержит элемента журнала. |

### См. также

* class [MapiJournal](../)
* namespace [Aspose.Email.Mapi](../../mapijournal/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(Stream, CancellationToken) {#loadasync}

Асинхронно загружает [`MapiJournal`](../) из указанного потока.

```csharp
public static Task<MapiJournal> LoadAsync(Stream stream, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, который будет загружен. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Возвращает экземпляр [`MapiJournal`](../), загруженный из указанного потока.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |
| InvalidOperationException | Поток не содержит элемента журнала. |

### См. также

* class [MapiJournal](../)
* namespace [Aspose.Email.Mapi](../../mapijournal/)
* assembly [Aspose.Email](../../../)


