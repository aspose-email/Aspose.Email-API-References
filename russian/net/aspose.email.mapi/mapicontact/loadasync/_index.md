---
title: "MapiContact.LoadAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiContact. Асинхронно загружает MapiContact из указанного файла"
type: docs
weight: 200
url: /ru/net/aspose.email.mapi/mapicontact/loadasync/
---
## LoadAsync(string, CancellationToken) {#loadasync_1}

Загружает [`MapiContact`](../) из указанного файла асинхронно.

```csharp
public static Task<MapiContact> LoadAsync(string filePath, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу, который будет загружен. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Возвращает экземпляр [`MapiContact`](../), загруженный из указанного файла.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty`. |
| FileNotFoundException | Указанный файл не существует. |

### См. также

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(Stream, CancellationToken) {#loadasync}

Загружает [`MapiContact`](../) из указанного потока асинхронно.

```csharp
public static Task<MapiContact> LoadAsync(Stream stream, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, который будет загружен. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Возвращает экземпляр [`MapiContact`](../), загруженный из указанного потока.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |
| InvalidOperationException | Поток не содержит элемент контакта. |

### См. также

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)


