---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::UpdateTask 方法"
linktitle: "UpdateTask"
articleTitle: "UpdateTask"
second_title: "Aspose.Email for C++"
description: "更新指定的任务。"
type: docs
weight: 1580
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/updatetask/
---

## UpdateTask (1 of 5) {#updatetask_1}

更新指定的任务。

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
UpdateTask(System::SharedPtr < ExchangeTask > task)
```

| 参数 | 描述 |
| --- | --- |
| task | 包含任务信息的 ExchangeTask. |

---

## UpdateTask (2 of 5) {#updatetask_2}

更新指定的任务。

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
UpdateTask(System::SharedPtr < ExchangeTask > task, UpdateTaskOptions options)
```

| 参数 | 描述 |
| --- | --- |
| task | 包含任务信息的 ExchangeTask. |
| 选项 | 更新选项. |

---

## UpdateTask (3 of 5) {#updatetask_3}

更新指定的任务。

**Returns:** Task uri.

```cpp
UpdateTask(System::SharedPtr < Mapi::MapiTask > task)
```

| 参数 | 描述 |
| --- | --- |
| task | 包含任务信息的 MapiTask. |

---

## UpdateTask (4 of 5) {#updatetask_4}

更新指定的任务。

**Returns:** Task uri.

```cpp
UpdateTask(System::String uri, System::SharedPtr < Mapi::MapiTask > task)
```

| 参数 | 描述 |
| --- | --- |
| uri | 任务标识符 |
| task | 包含任务信息的 ExchangeTask. |

---

## UpdateTask (5 of 5) {#updatetask_5}

更新指定的任务。

**Returns:** Task uri.

```cpp
UpdateTask(System::String uri, System::SharedPtr < Mapi::MapiTask > task, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < Mapi::PropertyDescriptor >>> additionalProperties)
```

| 参数 | 描述 |
| --- | --- |
| uri | 任务标识符 |
| task | 包含任务信息的 ExchangeTask. |
| additionalProperties | 可用于 MAPI 对象的附加 MAPI 属性。 |

