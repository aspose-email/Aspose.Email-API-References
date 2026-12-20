---
title: "IGraphClientAsync.ListContactFoldersAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно получает коллекцию дочерних папок в корневой папке контактов"
type: docs
weight: 340
url: /ru/net/aspose.email.clients.graph/igraphclientasync/listcontactfoldersasync/
---
## IGraphClientAsync.ListContactFoldersAsync method

Асинхронно получает коллекцию дочерних папок в корневой папке контактов.

```csharp
public Task<FolderInfoCollection> ListContactFoldersAsync(ODataQueryBuilder queryBuilder = null, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| queryBuilder | ODataQueryBuilder | Необязательный конструктор запросов OData для фильтрации папок контактов. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит список подпапок корневой папки контактов.

### См. также

* class [FolderInfoCollection](../../folderinfocollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


