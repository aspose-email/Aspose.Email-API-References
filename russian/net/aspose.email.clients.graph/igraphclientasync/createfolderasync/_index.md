---
title: "IGraphClientAsync.CreateFolderAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно создаёт новую папку."
type: docs
weight: 80
url: /ru/net/aspose.email.clients.graph/igraphclientasync/createfolderasync/
---
## CreateFolderAsync(string, CancellationToken) {#createfolderasync_1}

Асинхронно создает новую папку.

```csharp
public Task<FolderInfo> CreateFolderAsync(string folderName, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderName | String | Имя папки. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит созданную папку.

### См. также

* class [FolderInfo](../../folderinfo/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)

---

## CreateFolderAsync(string, string, CancellationToken) {#createfolderasync}

Асинхронно создает новую папку внутри родительской папки.

```csharp
public Task<FolderInfo> CreateFolderAsync(string parentFolderId, string folderName, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderId | String | Идентификатор родительской папки. |
| folderName | String | Имя папки. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит созданную папку.

### См. также

* class [FolderInfo](../../folderinfo/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


