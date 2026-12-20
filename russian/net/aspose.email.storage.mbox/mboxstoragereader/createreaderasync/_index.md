---
title: "MboxStorageReader.CreateReaderAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MboxStorageReader. Создает экземпляр считывателя"
type: docs
weight: 170
url: /ru/net/aspose.email.storage.mbox/mboxstoragereader/createreaderasync/
---
## CreateReaderAsync(string, MboxLoadOptions, CancellationToken) {#createreaderasync_1}

Создаёт экземпляр считывателя.

```csharp
public static Task<MboxStorageReader> CreateReaderAsync(string fileName, MboxLoadOptions options, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Полное имя файла. |
| options | MboxLoadOptions | дополнительные параметры при загрузке хранилища Mbox[`MboxLoadOptions`](../../mboxloadoptions/). |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException |  |

### См. также

* class [MboxLoadOptions](../../mboxloadoptions/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## CreateReaderAsync(Stream, MboxLoadOptions, CancellationToken) {#createreaderasync}

Создаёт экземпляр считывателя.

```csharp
public static Task<MboxStorageReader> CreateReaderAsync(Stream stream, MboxLoadOptions options, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток. |
| options | MboxLoadOptions | дополнительные параметры при загрузке хранилища Mbox[`MboxLoadOptions`](../../mboxloadoptions/). |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Чтение [`MboxStorageReader`](../)

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException |  |

### См. также

* class [MboxLoadOptions](../../mboxloadoptions/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)


