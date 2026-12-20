---
title: "MboxStorageReader.SplitIntoAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MboxStorageReader. Делит хранилище mbox на части меньшего размера."
type: docs
weight: 160
url: /ru/net/aspose.email.storage.mbox/mboxstoragereader/splitintoasync/
---
## SplitIntoAsync(long, string, string, CancellationToken) {#splitintoasync}

Разделяет хранилище mbox на части меньшего размера.

```csharp
public Task SplitIntoAsync(long chunkSize, string outputPath, string partFileNamePrefix, 
    CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| chunkSize | Int64 | Приблизительный размер фрагмента в байтах. |
| outputPath | String | Путь к папке, в которой будут создаваться фрагменты. |
| partFileNamePrefix | String |  |
| token | CancellationToken | Объект CancellationToken, позволяющий при необходимости отменить операцию. |

### Возвращаемое значение

Объект Task

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Выбрасывает исключение, когда параметр path равен null или пуст. |

### См. также

* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## SplitIntoAsync(long, string, CancellationToken) {#splitintoasync_1}

Разделяет хранилище mbox на части меньшего размера.

```csharp
public Task SplitIntoAsync(long chunkSize, string outputPath, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| chunkSize | Int64 | Приблизительный размер фрагмента в байтах. |
| outputPath | String | Путь к папке, в которой будут создаваться фрагменты. |
| token | CancellationToken | Объект CancellationToken, позволяющий при необходимости отменить операцию. |

### Возвращаемое значение

Объект Task

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Выбрасывает исключение, когда параметр path равен null или пуст. |

### См. также

* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)


