---
title: "IEWSClient.CreateTask"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Создаёт указанную задачу в папке задач по умолчанию."
type: docs
weight: 550
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/createtask/
---
## CreateTask(ExchangeTask) {#createtask}

Создает указанную задачу в папке задач по умолчанию.

```csharp
public string CreateTask(ExchangeTask task)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| задача | ExchangeTask | Задача для создания. |

### Возвращаемое значение

URI задачи

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *task* равно `null`. |

### См. также

* class [ExchangeTask](../../exchangetask/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## CreateTask(string, ExchangeTask) {#createtask_1}

Создает указанную задачу в указанной папке.

```csharp
public string CreateTask(string folder, ExchangeTask task)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | Папка, в которой должна быть создана задача. |
| задача | ExchangeTask | Задача для создания. |

### Возвращаемое значение

URI задачи

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folder* равно `null` или `empty`. |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *task* равно `null`. |

### См. также

* class [ExchangeTask](../../exchangetask/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


