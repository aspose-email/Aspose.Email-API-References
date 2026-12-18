---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::ListItems 方法"
linktitle: "ListItems"
articleTitle: "ListItems"
second_title: "Aspose.Email for C++"
description: "检索指定文件夹中项目 URI 的列表。"
type: docs
weight: 990
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/listitems/
---

## ListItems (1 of 6) {#listitems_1}

检索指定文件夹中项目 URI 的列表。

**Returns:** Returns list of item uries

```cpp
ListItems(System::String folder)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 用于搜索项目的文件夹 |

---

## ListItems (2 of 6) {#listitems_2}

检索指定文件夹中项目 URI 的列表。

**Returns:** Returns list of item uries

```cpp
ListItems(System::String folder, System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 用于搜索项目的文件夹 |
| 查询 | 选择项目的附加条件 |

---

## ListItems (3 of 6) {#listitems_3}

检索指定文件夹中项目 URI 的列表。

**Returns:** Returns list of item uries

```cpp
ListItems(System::String folder, System::SharedPtr < Tools::Search::MailQuery > query, bool recursive)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 用于搜索项目的文件夹 |
| 查询 | 选择项目的附加条件 |
| 递归 | 指定请求是否应递归。 |

---

## ListItems (4 of 6) {#listitems_4}

检索指定文件夹中项目 URI 的列表。

**Returns:** Returns list of item uries

```cpp
ListItems(System::String mailbox, System::String folder)
```

| 参数 | 描述 |
| --- | --- |
| 邮箱 | 用于初始化文件夹 ID 类的邮箱。 |
| 文件夹 | 用于搜索项目的文件夹 |

---

## ListItems (5 of 6) {#listitems_5}

检索指定文件夹中项目 URI 的列表。

**Returns:** Returns list of item uries

```cpp
ListItems(System::String mailbox, System::String folder, System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| 邮箱 | 用于初始化文件夹 ID 类的邮箱。 |
| 文件夹 | 用于搜索项目的文件夹 |
| 查询 | 选择项目的附加条件 |

---

## ListItems (6 of 6) {#listitems_6}

检索指定文件夹中项目 URI 的列表。

**Returns:** Returns list of item uries

```cpp
ListItems(System::String mailbox, System::String folder, System::SharedPtr < Tools::Search::MailQuery > query, bool recursive)
```

| 参数 | 描述 |
| --- | --- |
| 邮箱 | 用于初始化文件夹 ID 类的邮箱。 |
| 文件夹 | 用于搜索项目的文件夹 |
| 查询 | 选择项目的附加条件 |
| 递归 | 指定请求是否应递归。 |

