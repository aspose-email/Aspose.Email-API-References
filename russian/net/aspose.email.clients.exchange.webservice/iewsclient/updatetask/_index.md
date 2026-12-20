---
title: "IEWSClient.UpdateTask"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Обновляет указанную задачу."
type: docs
weight: 1520
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/updatetask/
---
## UpdateTask(MapiTask) {#updatetask}

Обновляет указанную задачу.

```csharp
public string UpdateTask(MapiTask task)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| task | MapiTask | Объект [`MapiTask`](../../../aspose.email.mapi/mapitask/) с информацией о задаче. |

### Возвращаемое значение

URI задачи.

### См. также

* class [MapiTask](../../../aspose.email.mapi/mapitask/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## UpdateTask(string, MapiTask) {#updatetask_1}

Обновляет указанную задачу.

```csharp
public string UpdateTask(string uri, MapiTask task)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| uri | String | Идентификатор задачи |
| task | MapiTask | Объект [`ExchangeTask`](../../exchangetask/) с информацией о задаче. |

### Возвращаемое значение

URI задачи.

### См. также

* class [MapiTask](../../../aspose.email.mapi/mapitask/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## UpdateTask(string, MapiTask, IEnumerable&lt;PropertyDescriptor&gt;) {#updatetask_2}

Обновляет указанную задачу.

```csharp
public string UpdateTask(string uri, MapiTask task, 
    IEnumerable<PropertyDescriptor> additionalProperties)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| uri | String | Идентификатор задачи |
| task | MapiTask | Объект [`ExchangeTask`](../../exchangetask/) с информацией о задаче. |
| additionalProperties | IEnumerable`1 | Дополнительные свойства MAPI, которые могут использоваться в объекте MAPI. |

### Возвращаемое значение

URI задачи.

### См. также

* class [MapiTask](../../../aspose.email.mapi/mapitask/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## UpdateTask(ExchangeTask) {#updatetask_3}

Обновляет указанную задачу.

```csharp
public void UpdateTask(ExchangeTask task)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| task | ExchangeTask | Объект [`ExchangeTask`](../../exchangetask/) с информацией о задаче. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | Свойство UniqueUri объекта *task* равно `null` или `empty`. |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *task* равно `null`. |

### См. также

* class [ExchangeTask](../../exchangetask/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## UpdateTask(ExchangeTask, UpdateTaskOptions) {#updatetask_4}

Обновляет указанную задачу.

```csharp
public void UpdateTask(ExchangeTask task, UpdateTaskOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| task | ExchangeTask | Объект [`ExchangeTask`](../../exchangetask/) с информацией о задаче. |
| options | UpdateTaskOptions | Опции обновления. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | Свойство UniqueUri объекта *task* равно `null` или `empty`. |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *task* равно `null`. |

### См. также

* class [ExchangeTask](../../exchangetask/)
* enum [UpdateTaskOptions](../../updatetaskoptions/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


