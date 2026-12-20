---
title: "IGraphClientAsync.CreateContactAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно создает контакт в указанной папке"
type: docs
weight: 70
url: /ru/net/aspose.email.clients.graph/igraphclientasync/createcontactasync/
---
## IGraphClientAsync.CreateContactAsync method

Асинхронно создает контакт в указанной папке.

```csharp
public Task<MapiContact> CreateContactAsync(string folderId, MapiContact contact, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderId | String | Идентификатор папки, в которой будет создан контакт. |
| contact | MapiContact | Объект [`MapiContact`](../../../aspose.email.mapi/mapicontact/) для создания. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит созданный [`MapiContact`](../../../aspose.email.mapi/mapicontact/).

### См. также

* class [MapiContact](../../../aspose.email.mapi/mapicontact/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


