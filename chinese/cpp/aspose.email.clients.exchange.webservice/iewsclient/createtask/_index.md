---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::CreateTask 方法"
linktitle: "CreateTask"
articleTitle: "CreateTask"
second_title: "Aspose.Email for C++"
description: "在默认任务文件夹中创建给定的任务。"
type: docs
weight: 210
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/createtask/
---

## CreateTask (1 of 2) {#createtask_1}

在默认任务文件夹中创建给定的任务。

**Returns:** A task uri

```cpp
CreateTask(System::SharedPtr < ExchangeTask > task)
```

| 参数 | 描述 |
| --- | --- |
| task | 要创建的任务。 |

---

## CreateTask (2 of 2) {#createtask_2}

在指定的文件夹中创建给定的任务。

**Returns:** A task uri

```cpp
CreateTask(System::String folder, System::SharedPtr < ExchangeTask > task)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 任务应创建的文件夹。 |
| task | 要创建的任务。 |

