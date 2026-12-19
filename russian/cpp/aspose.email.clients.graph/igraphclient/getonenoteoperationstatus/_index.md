---
title: "Aspose::Email::Clients::Graph::IGraphClient::GetOneNoteOperationStatus метод"
linktitle: "GetOneNoteOperationStatus"
articleTitle: "GetOneNoteOperationStatus"
second_title: "Aspose.Email for C++"
description: "Получить статус длительной операции OneNote."
type: docs
weight: 360
url: /ru/cpp/aspose.email.clients.graph/igraphclient/getonenoteoperationstatus/
---

## GetOneNoteOperationStatus {#getonenoteoperationstatus}

Получить статус длительной операции OneNote. Это относится к операциям, которые возвращают заголовок Operation-Location в ответе, таким как CopyNotebook, CopyToNotebook, CopyToSectionGroup и CopyToSection. Вы можете опрашивать конечную точку Operation-Location, пока свойство status не вернёт значение completed или failed. Если статус completed, свойство resourceLocation содержит URI конечной точки ресурса. Если статус failed, свойства error и @api.diagnostics предоставляют информацию об ошибке.

**Returns:** virtual System::SharedPtr < OnenoteOperation > Aspose::Email::Clients::Graph::

```cpp
GetOneNoteOperationStatus(System::String operationId)
```

| Параметр | Описание |
| --- | --- |
| operationId | Идентификатор операции |

