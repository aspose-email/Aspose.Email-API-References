---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::ListAppointments 方法"
linktitle: "ListAppointments"
articleTitle: "ListAppointments"
second_title: "Aspose.Email for C++"
description: "检索默认日历文件夹的约会列表。"
type: docs
weight: 940
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/listappointments/
---

## ListAppointments (1 of 8) {#listappointments_1}

检索默认日历文件夹的约会列表。

**Returns:** Returns array of appointments

```cpp
ListAppointments()
```

---

## ListAppointments (2 of 8) {#listappointments_2}

检索默认日历文件夹的约会列表。

**Returns:** Returns array of appointments

```cpp
ListAppointments(bool recursive)
```

| 参数 | 描述 |
| --- | --- |
| 递归 | 指示是否进行递归列出。 |

---

## ListAppointments (3 of 8) {#listappointments_3}

检索默认日历文件夹的约会列表。

**Returns:** Returns array of appointments

```cpp
ListAppointments(System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| 查询 | 表示约会搜索条件的 MailQuery。 |

---

## ListAppointments (4 of 8) {#listappointments_4}

检索默认日历文件夹的约会列表。

**Returns:** Returns array of appointments

```cpp
ListAppointments(System::SharedPtr < Tools::Search::MailQuery > query, bool recursive)
```

| 参数 | 描述 |
| --- | --- |
| 查询 | 表示约会搜索条件的 MailQuery。 |
| 递归 | 指示是否进行递归列出。 |

---

## ListAppointments (5 of 8) {#listappointments_5}

检索默认日历文件夹的约会列表。

**Returns:** Returns array of appointments

```cpp
ListAppointments(System::String folderUri)
```

| 参数 | 描述 |
| --- | --- |
| extendedProperties | 检索项的扩展属性 |

---

## ListAppointments (6 of 8) {#listappointments_6}

检索指定日历文件夹的约会列表

**Returns:** Returns array of appointments

```cpp
ListAppointments(System::String folderUri, bool recursive)
```

| 参数 | 描述 |
| --- | --- |
| folderUri | 用于搜索约会的文件夹。 |
| 递归 | 指示是否进行递归列出。 |

---

## ListAppointments (7 of 8) {#listappointments_7}

检索指定日历文件夹的约会列表

**Returns:** Returns array of appointments

```cpp
ListAppointments(System::String folderUri, System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| folderUri | 用于搜索约会的文件夹。 |
| 查询 | 表示约会搜索条件的 MailQuery。 |

---

## ListAppointments (8 of 8) {#listappointments_8}

检索指定日历文件夹的约会列表

**Returns:** Returns array of appointments

```cpp
ListAppointments(System::String folderUri, System::SharedPtr < Tools::Search::MailQuery > query, bool recursive)
```

| 参数 | 描述 |
| --- | --- |
| folderUri | 用于搜索约会的文件夹。 |
| 查询 | 表示约会搜索条件的 MailQuery。 |
| 递归 | 指示是否进行递归列出。 |

