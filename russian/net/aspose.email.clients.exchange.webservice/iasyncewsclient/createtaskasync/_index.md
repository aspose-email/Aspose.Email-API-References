---
title: "IAsyncEwsClient.CreateTaskAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Создаёт указанную задачу в заданной папке"
type: docs
weight: 140
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/createtaskasync/
---
## IAsyncEwsClient.CreateTaskAsync method

Создает указанную задачу в указанной папке.

```csharp
public Task<string> CreateTaskAsync(ExchangeTask task, string folder = null, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| задача | ExchangeTask | Задача для создания. |
| folder | String | Папка, в которой должна быть создана задача. Папка [`TasksUri`](../../../aspose.email.clients.exchange/exchangemailboxinfo/tasksuri/) используется по умолчанию. |
| cancellationToken | CancellationToken | Токен отмены. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *task* равно `null`. |

### См. также

* class [ExchangeTask](../../exchangetask/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


