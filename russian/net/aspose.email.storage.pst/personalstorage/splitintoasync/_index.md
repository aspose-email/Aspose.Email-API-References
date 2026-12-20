---
title: "PersonalStorage.SplitIntoAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Асинхронно разбивает PST на файлы приблизительно указанного размера."
type: docs
weight: 390
url: /ru/net/aspose.email.storage.pst/personalstorage/splitintoasync/
---
## SplitIntoAsync(long, string, CancellationToken) {#splitintoasync_1}

Асинхронно разделяет PST на файлы приблизительно указанного размера.

```csharp
public Task SplitIntoAsync(long chunkSize, string path, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| chunkSize | Int64 | Приблизительный размер каждого файла PST в байтах. Он должен быть больше 271,360 байт. |
| path | String | Папка, в которой будут создаваться файлы PST. |
| token | CancellationToken | Токен для отмены операции. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *path* равно `null` или пустой. |
| ArgumentException | *chunkSize* не больше 271,360 байт, минимального размера файла PST. |
| InvalidOperationException | Библиотека работает в режиме оценки, и *chunkSize* больше 100,000,000 байт. |

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## SplitIntoAsync(long, string, string, CancellationToken) {#splitintoasync}

Асинхронно разделяет PST на файлы приблизительно указанного размера, именованных с префиксом.

```csharp
public Task SplitIntoAsync(long chunkSize, string partFileNamePrefix, string path, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| chunkSize | Int64 | Приблизительный размер каждого файла PST в байтах. Он должен быть больше 271,360 байт. |
| partFileNamePrefix | String | Префикс имён файлов. Если он `null` или пустой, файлы будут называться без префикса. |
| path | String | Папка, в которой будут создаваться файлы PST. |
| token | CancellationToken | Токен для отмены операции. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *path* равно `null` или пустой. |
| ArgumentException | *chunkSize* не больше 271,360 байт, минимального размера файла PST. |
| InvalidOperationException | Библиотека работает в режиме оценки, и *chunkSize* больше 100,000,000 байт. |

## Замечания

Файлы именуются по шаблону `{prefix}_part{number}.pst`; без префикса часть `{prefix}` опускается. Событие `StorageProcessed` вызывается после создания каждого файла.

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## SplitIntoAsync(IList&lt;MailQuery&gt;, string, CancellationToken) {#splitintoasync_3}

Асинхронно разделяет PST на несколько файлов по критериям поиска.

```csharp
public Task SplitIntoAsync(IList<MailQuery> criteria, string path, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| criteria | IList`1 | Критерий поиска. Для сообщений, соответствующих каждому [`MailQuery`](../../../aspose.email.tools.search/mailquery/), создаётся отдельный PST. |
| path | String | Папка, в которой будут создаваться файлы PST. |
| token | CancellationToken | Токен для отмены операции. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *path* равно `null` или пустой. |

### См. также

* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## SplitIntoAsync(IList&lt;MailQuery&gt;, string, string, CancellationToken) {#splitintoasync_2}

Асинхронно разделяет PST на несколько файлов по критериям поиска, именованных с префиксом.

```csharp
public Task SplitIntoAsync(IList<MailQuery> criteria, string partFileNamePrefix, string path, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| criteria | IList`1 | Критерий поиска. Для сообщений, соответствующих каждому [`MailQuery`](../../../aspose.email.tools.search/mailquery/), создаётся отдельный PST. |
| partFileNamePrefix | String | Префикс имён файлов. Если он `null` или пустой, файлы будут называться без префикса. |
| path | String | Папка, в которой будут создаваться файлы PST. |
| token | CancellationToken | Токен для отмены операции. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *path* равно `null` или пустой. |

## Замечания

Файлы именуются по шаблону `{prefix}_part{number}.pst`; без префикса часть `{prefix}` опускается. Событие `StorageProcessed` вызывается после создания каждого файла.

### См. также

* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


