---
title: "IGraphClient.GetOneNoteOperationStatus"
second_title: "Aspose.Email для .NET справка по API"
description: "IGraphClient метод. Получить статус длительной операции OneNote. Это относится к операциям, которые возвращают заголовок OperationLocation в ответе, таким как CopyNotebook, CopyToNotebook, CopyToSectionGroup и CopyToSection. Вы можете опрашивать конечную точку OperationLocation, пока свойство status не вернёт значение completed или failed. Если статус completed, свойство resourceLocation содержит URI конечной точки ресурса. Если статус failed, свойства error и api.diagnostics предоставляют информацию об ошибке."
type: docs
weight: 370
url: /ru/net/aspose.email.clients.graph/igraphclient/getonenoteoperationstatus/
---
## IGraphClient.GetOneNoteOperationStatus method

Получить статус длительной операции OneNote. Это относится к операциям, которые возвращают заголовок Operation-Location в ответе, таким как CopyNotebook, CopyToNotebook, CopyToSectionGroup и CopyToSection. Вы можете опрашивать конечную точку Operation-Location, пока свойство status не вернёт значение completed или failed. Если статус completed, свойство resourceLocation содержит URI конечной точки ресурса. Если статус failed, свойства error и @api.diagnostics предоставляют информацию об ошибке.

```csharp
public OnenoteOperation GetOneNoteOperationStatus(string operationId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| operationId | String | Идентификатор операции |

### См. также

* class [OnenoteOperation](../../onenoteoperation/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)


