---
title: "IGraphClientAsync.GetContactFolderAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Получает основную папку контактов. Этот метод требует, чтобы в основной папке контактов существовал хотя бы один контакт, иначе он вернёт null. https//learn.microsoft.com/enus/answers/questions/854621/howtogetfolderidofdefaultcontactsfolderwh"
type: docs
weight: 260
url: /ru/net/aspose.email.clients.graph/igraphclientasync/getcontactfolderasync/
---
## IGraphClientAsync.GetContactFolderAsync method

Получает основную папку контактов. Этот метод требует наличия хотя бы одного контакта в основной папке контактов, иначе вернёт null. https://learn.microsoft.com/en-us/answers/questions/854621/how-to-get-folder-id-of-default-contacts-folder-wh

```csharp
public Task<FolderInfo> GetContactFolderAsync(CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит основную папку контактов.

### См. также

* class [FolderInfo](../../folderinfo/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


