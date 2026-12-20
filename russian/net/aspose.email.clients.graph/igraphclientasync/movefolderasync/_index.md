---
title: "IGraphClientAsync.MoveFolderAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно перемещает почтовую папку и её содержимое в другую почтовую папку."
type: docs
weight: 440
url: /ru/net/aspose.email.clients.graph/igraphclientasync/movefolderasync/
---
## IGraphClientAsync.MoveFolderAsync method

Асинхронно перемещает почтовую папку и её содержимое в другую почтовую папку.

```csharp
public Task<FolderInfo> MoveFolderAsync(string newParentId, string itemId, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| newParentId | String | Идентификатор новой родительской папки. |
| itemId | String | Идентификатор элемента, который будет перемещён. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит перемещённую папку.

### См. также

* class [FolderInfo](../../folderinfo/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


