---
title: "PersonalStorage.MergeWithAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Асинхронно объединяет один или несколько других PST‑файлов в этот PST"
type: docs
weight: 340
url: /ru/net/aspose.email.storage.pst/personalstorage/mergewithasync/
---
## MergeWithAsync(string[], CancellationToken) {#mergewithasync_1}

Асинхронно объединяет один или несколько других файлов PST в этот PST.

```csharp
public Task MergeWithAsync(string[] sourceFileNames, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourceFileNames | String[] | Пути к PST‑файлам, которые нужно объединить. |
| token | CancellationToken | Токен для отмены операции. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *sourceFileNames* равно `null`. |
| ArgumentException | Элемент *sourceFileNames* равен `null` или пуст. |

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## MergeWithAsync(Stream[], CancellationToken) {#mergewithasync}

Асинхронно объединяет один или несколько других потоков PST в этот PST.

```csharp
public Task MergeWithAsync(Stream[] sourceStreams, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourceStreams | Stream[] | Потоки с данными PST для объединения. |
| token | CancellationToken | Токен для отмены операции. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *sourceStreams* равно `null`. |
| ArgumentException | Элемент *sourceStreams* равен `null`. |

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


