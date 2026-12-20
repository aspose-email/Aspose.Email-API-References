---
title: "IGraphClientAsync.CopyNotebookAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно копирует блокнот"
type: docs
weight: 30
url: /ru/net/aspose.email.clients.graph/igraphclientasync/copynotebookasync/
---
## IGraphClientAsync.CopyNotebookAsync method

Асинхронно копирует блокнот.

```csharp
public Task<string> CopyNotebookAsync(string itemId, string groupId, string renameAs, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| itemId | String | Идентификатор блокнота для копирования. |
| groupId | String | Идентификатор группы, в которую копируется блокнот. |
| renameAs | String | Новое имя скопированного блокнота. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит идентификатор операции или её статус.

### См. также

* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


