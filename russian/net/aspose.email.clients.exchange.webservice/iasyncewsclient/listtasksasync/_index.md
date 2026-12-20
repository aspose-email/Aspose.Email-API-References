---
title: "IAsyncEwsClient.ListTasksAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Получает списки задач Exchange"
type: docs
weight: 500
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listtasksasync/
---
## IAsyncEwsClient.ListTasksAsync method

Получает списки задач Exchange.

```csharp
public Task<TaskCollection> ListTasksAsync(string folder = null, int maxNumberOfItems = 0, 
    MailQuery query = null, bool recursive = false, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | Папка задач |
| maxNumberOfItems | Int32 | Максимальное количество элементов |
| запрос | MailQuery | Запрос почты |
| рекурсивный | Boolean | Получить задачи рекурсивно |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Коллекция задач

### См. также

* class [TaskCollection](../../../aspose.email.calendar/taskcollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


