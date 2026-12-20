---
title: "MboxStorageReader.SplitInto"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MboxStorageReader. Делит хранилище mbox на части меньшего размера."
type: docs
weight: 150
url: /ru/net/aspose.email.storage.mbox/mboxstoragereader/splitinto/
---
## SplitInto(long, string) {#splitinto_2}

Разделяет хранилище mbox на части меньшего размера.

```csharp
public void SplitInto(long chunkSize, string outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| chunkSize | Int64 | Приблизительный размер фрагмента в байтах. |
| outputPath | String | Путь к папке, в которой будут создаваться фрагменты. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Выбрасывает исключение, когда параметр path равен null или пуст. |

### См. также

* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## SplitInto(long, string, string) {#splitinto_3}

```csharp
public void SplitInto(long chunkSize, string outputPath, string partFileNamePrefix)
```

### См. также

* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)


