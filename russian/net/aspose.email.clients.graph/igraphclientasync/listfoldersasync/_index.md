---
title: "IGraphClientAsync.ListFoldersAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно перечисляет папки из корневой папки"
type: docs
weight: 360
url: /ru/net/aspose.email.clients.graph/igraphclientasync/listfoldersasync/
---
## ListFoldersAsync(ODataQueryBuilder, CancellationToken) {#listfoldersasync}

Асинхронно перечисляет папки из корневой папки.

```csharp
public Task<FolderInfoCollection> ListFoldersAsync(ODataQueryBuilder queryBuilder = null, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| queryBuilder | ODataQueryBuilder | Необязательный построитель OData‑запросов для фильтрации папок. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит список подпапок корневой папки.

### См. также

* class [FolderInfoCollection](../../folderinfocollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)

---

## ListFoldersAsync(string, ODataQueryBuilder, CancellationToken) {#listfoldersasync_1}

Асинхронно перечисляет папки из родительской папки.

```csharp
public Task<FolderInfoCollection> ListFoldersAsync(string id, 
    ODataQueryBuilder queryBuilder = null, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | String | Идентификатор родительской папки. |
| queryBuilder | ODataQueryBuilder | Необязательный построитель OData‑запросов для фильтрации папок. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит список подпапок папки.

### См. также

* class [FolderInfoCollection](../../folderinfocollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


