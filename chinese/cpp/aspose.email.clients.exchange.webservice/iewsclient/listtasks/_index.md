---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::ListTasks 方法"
linktitle: "ListTasks"
articleTitle: "ListTasks"
second_title: "Aspose.Email for C++"
description: "检索默认文件夹的 Exchange 任务列表。"
type: docs
weight: 1070
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/listtasks/
---

## ListTasks (1 of 6) {#listtasks_1}

检索默认文件夹的 Exchange 任务列表。

**Returns:** Tasks collection

```cpp
ListTasks()
```

---

## ListTasks (2 of 6) {#listtasks_2}

检索 Exchange 任务的列表。

**Returns:** Tasks collection

```cpp
ListTasks(System::String folder)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 任务文件夹 |

---

## ListTasks (3 of 6) {#listtasks_3}

检索 Exchange 任务的列表。

**Returns:** Tasks collection

```cpp
ListTasks(System::String folder, int32_t maxNumberOfItems)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 任务文件夹 |
| maxNumberOfItems | 最大项目数 |

---

## ListTasks (4 of 6) {#listtasks_4}

检索 Exchange 任务的列表。

**Returns:** Tasks collection

```cpp
ListTasks(System::String folder, int32_t maxNumberOfItems, System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 任务文件夹 |
| maxNumberOfItems | 最大项目数 |
| 查询 | 邮件查询 |

---

## ListTasks (5 of 6) {#listtasks_5}

检索 Exchange 任务的列表。

**Returns:** Tasks collection

```cpp
ListTasks(System::String folder, int32_t maxNumberOfItems, System::SharedPtr < Tools::Search::MailQuery > query, bool recursive)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 任务文件夹 |
| maxNumberOfItems | 最大项目数 |
| 查询 | 邮件查询 |
| 递归 | 递归检索任务 |

---

## ListTasks (6 of 6) {#listtasks_6}

检索 Exchange 任务的列表。

**Returns:** Tasks collection

```cpp
ListTasks(System::String folder, System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 任务文件夹 |
| 查询 | 邮件查询 |

