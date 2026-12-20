---
title: "IEWSClient.CreateTask"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。在默认任务文件夹中创建给定的任务"
type: docs
weight: 550
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/createtask/
---
## CreateTask(ExchangeTask) {#createtask}

在默认任务文件夹中创建给定的任务。

```csharp
public string CreateTask(ExchangeTask task)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| task | ExchangeTask | 要创建的任务。 |

### 返回值

任务 URI

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *task* 为 `null`。 |

### 另请参见

* class [ExchangeTask](../../exchangetask/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## CreateTask(string, ExchangeTask) {#createtask_1}

在指定文件夹中创建给定的任务。

```csharp
public string CreateTask(string folder, ExchangeTask task)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 任务应创建的文件夹。 |
| task | ExchangeTask | 要创建的任务。 |

### 返回值

任务 URI

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folder* 为 `null` 或 `empty`。 |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *task* 为 `null`。 |

### 另请参见

* class [ExchangeTask](../../exchangetask/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


