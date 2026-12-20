---
title: "MapiDistributionList.LoadAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "MapiDistributionList method. Асинхронно загружает MapiDistributionList из указанного файла."
type: docs
weight: 100
url: /ru/net/aspose.email.mapi/mapidistributionlist/loadasync/
---
## LoadAsync(string, CancellationToken) {#loadasync_1}

Асинхронно загружает [`MapiDistributionList`](../) из указанного файла.

```csharp
public static Task<MapiDistributionList> LoadAsync(string filePath, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу, который будет загружен. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Возвращает экземпляр [`MapiDistributionList`](../), загруженный из указанного файла.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty`. |
| FileNotFoundException | Указанный файл не существует. |
| InvalidOperationException | Файл не содержит элемента списка рассылки. |

### См. также

* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(Stream, CancellationToken) {#loadasync}

Асинхронно загружает [`MapiDistributionList`](../) из указанного потока.

```csharp
public static Task<MapiDistributionList> LoadAsync(Stream stream, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, который будет загружен. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Возвращает экземпляр [`MapiDistributionList`](../), загруженный из указанного потока.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |
| InvalidOperationException | Поток не содержит элемента списка рассылки. |

### См. также

* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)


