---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::UpdateTask метод"
linktitle: "UpdateTask"
articleTitle: "UpdateTask"
second_title: "Aspose.Email for C++"
description: "Обновляет указанную задачу."
type: docs
weight: 1580
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/updatetask/
---

## UpdateTask (1 of 5) {#updatetask_1}

Обновляет указанную задачу.

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
UpdateTask(System::SharedPtr < ExchangeTask > task)
```

| Параметр | Описание |
| --- | --- |
| задача | ExchangeTask, содержащий информацию о задаче. |

---

## UpdateTask (2 of 5) {#updatetask_2}

Обновляет указанную задачу.

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
UpdateTask(System::SharedPtr < ExchangeTask > task, UpdateTaskOptions options)
```

| Параметр | Описание |
| --- | --- |
| задача | ExchangeTask, содержащий информацию о задаче. |
| options | Параметры обновления. |

---

## UpdateTask (3 of 5) {#updatetask_3}

Обновляет указанную задачу.

**Returns:** Task uri.

```cpp
UpdateTask(System::SharedPtr < Mapi::MapiTask > task)
```

| Параметр | Описание |
| --- | --- |
| задача | MapiTask, содержащий информацию о задаче. |

---

## UpdateTask (4 of 5) {#updatetask_4}

Обновляет указанную задачу.

**Returns:** Task uri.

```cpp
UpdateTask(System::String uri, System::SharedPtr < Mapi::MapiTask > task)
```

| Параметр | Описание |
| --- | --- |
| uri | Идентификатор задачи |
| задача | ExchangeTask, содержащий информацию о задаче. |

---

## UpdateTask (5 of 5) {#updatetask_5}

Обновляет указанную задачу.

**Returns:** Task uri.

```cpp
UpdateTask(System::String uri, System::SharedPtr < Mapi::MapiTask > task, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < Mapi::PropertyDescriptor >>> additionalProperties)
```

| Параметр | Описание |
| --- | --- |
| uri | Идентификатор задачи |
| задача | ExchangeTask, содержащий информацию о задаче. |
| additionalProperties | Дополнительные свойства MAPI, которые могут использоваться в объекте MAPI. |

