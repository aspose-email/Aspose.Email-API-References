---
title: "IEWSClient.UpdateTask"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。更新指定的任务"
type: docs
weight: 1520
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/updatetask/
---
## UpdateTask(MapiTask) {#updatetask}

更新指定的任务。

```csharp
public string UpdateTask(MapiTask task)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| task | MapiTask | 一个 [`MapiTask`](../../../aspose.email.mapi/mapitask/) 包含任务信息。 |

### 返回值

任务 URI。

### 另请参见

* class [MapiTask](../../../aspose.email.mapi/mapitask/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## UpdateTask(string, MapiTask) {#updatetask_1}

更新指定的任务。

```csharp
public string UpdateTask(string uri, MapiTask task)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uri | 字符串 | 任务标识符 |
| task | MapiTask | 一个 [`ExchangeTask`](../../exchangetask/) 包含任务信息。 |

### 返回值

任务 URI。

### 另请参见

* class [MapiTask](../../../aspose.email.mapi/mapitask/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## UpdateTask(string, MapiTask, IEnumerable&lt;PropertyDescriptor&gt;) {#updatetask_2}

更新指定的任务。

```csharp
public string UpdateTask(string uri, MapiTask task, 
    IEnumerable<PropertyDescriptor> additionalProperties)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uri | 字符串 | 任务标识符 |
| task | MapiTask | 一个 [`ExchangeTask`](../../exchangetask/) 包含任务信息。 |
| additionalProperties | IEnumerable`1 | 可在 MAPI 对象中使用的附加 MAPI 属性。 |

### 返回值

任务 URI。

### 另请参见

* class [MapiTask](../../../aspose.email.mapi/mapitask/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## UpdateTask(ExchangeTask) {#updatetask_3}

更新指定的任务。

```csharp
public void UpdateTask(ExchangeTask task)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| task | ExchangeTask | 一个 [`ExchangeTask`](../../exchangetask/) 包含任务信息。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *task* 的 UniqueUri 属性为 `null` 或 `empty`。 |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *task* 为 `null`。 |

### 另请参见

* class [ExchangeTask](../../exchangetask/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## UpdateTask(ExchangeTask, UpdateTaskOptions) {#updatetask_4}

更新指定的任务。

```csharp
public void UpdateTask(ExchangeTask task, UpdateTaskOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| task | ExchangeTask | 一个 [`ExchangeTask`](../../exchangetask/) 包含任务信息。 |
| options | UpdateTaskOptions | 一个更新选项。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *task* 的 UniqueUri 属性为 `null` 或 `empty`。 |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *task* 为 `null`。 |

### 另请参见

* class [ExchangeTask](../../exchangetask/)
* enum [UpdateTaskOptions](../../updatetaskoptions/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


