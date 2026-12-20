---
title: "IGraphClientAsync.CreateAttachmentAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно создаёт вложение в указанном родительском элементе"
type: docs
weight: 40
url: /ru/net/aspose.email.clients.graph/igraphclientasync/createattachmentasync/
---
## IGraphClientAsync.CreateAttachmentAsync method

Асинхронно создает вложение в указанном родительском элементе.

```csharp
public Task<MapiAttachment> CreateAttachmentAsync(string parentId, MapiAttachment attachment, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| parentId | String | Идентификатор родительского элемента (сообщение, событие и т.д.). |
| attachment | MapiAttachment | Объект [`MapiAttachment`](../../../aspose.email.mapi/mapiattachment/) для создания. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит созданный [`MapiAttachment`](../../../aspose.email.mapi/mapiattachment/).

### См. также

* class [MapiAttachment](../../../aspose.email.mapi/mapiattachment/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


