---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::ListAppointmentsByPage 方法"
linktitle: "ListAppointmentsByPage"
articleTitle: "ListAppointmentsByPage"
second_title: "Aspose.Email for C++"
description: "检索日历文件夹的约会页面。"
type: docs
weight: 950
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/listappointmentsbypage/
---

## ListAppointmentsByPage (1 of 8) {#listappointmentsbypage_1}

检索日历文件夹的约会页面。

**Returns:** Returns page with appointments

```cpp
ListAppointmentsByPage(int32_t itemsPerPage)
```

| 参数 | 描述 |
| --- | --- |
| itemsPerPage | 页面中项目的数量 |

---

## ListAppointmentsByPage (2 of 8) {#listappointmentsbypage_2}

检索日历文件夹的约会页面。

**Returns:** Returns page with appointments

```cpp
ListAppointmentsByPage(int32_t itemsPerPage, int32_t itemOffset)
```

| 参数 | 描述 |
| --- | --- |
| itemsPerPage | 页面中项目的数量 |
| itemOffset | 视图中下一个项目的偏移量 |

---

## ListAppointmentsByPage (3 of 8) {#listappointmentsbypage_3}

检索日历文件夹的约会页面。

**Returns:** Returns page with appointments

```cpp
ListAppointmentsByPage(System::SharedPtr < Tools::Search::MailQuery > query, int32_t itemsPerPage)
```

| 参数 | 描述 |
| --- | --- |
| 查询 | 表示约会搜索条件的 MailQuery。 |
| itemsPerPage | 页面中项目的数量 |

---

## ListAppointmentsByPage (4 of 8) {#listappointmentsbypage_4}

检索日历文件夹的约会页面。

**Returns:** Returns page with appointments

```cpp
ListAppointmentsByPage(System::SharedPtr < Tools::Search::MailQuery > query, int32_t itemsPerPage, int32_t itemOffset)
```

| 参数 | 描述 |
| --- | --- |
| 查询 | 表示约会搜索条件的 MailQuery。 |
| itemsPerPage | 页面中项目的数量 |
| itemOffset | 视图中下一个项目的偏移量 |

---

## ListAppointmentsByPage (5 of 8) {#listappointmentsbypage_5}

检索指定日历文件夹的约会页面

**Returns:** Returns collection of appointments

```cpp
ListAppointmentsByPage(System::String folderUri, int32_t itemsPerPage)
```

| 参数 | 描述 |
| --- | --- |
| folderUri | 用于搜索约会的文件夹。 |
| itemsPerPage | 页面中项目的数量 |

---

## ListAppointmentsByPage (6 of 8) {#listappointmentsbypage_6}

检索指定日历文件夹的约会页面

**Returns:** Returns page with appointments

```cpp
ListAppointmentsByPage(System::String folderUri, int32_t itemsPerPage, int32_t itemOffset)
```

| 参数 | 描述 |
| --- | --- |
| folderUri | 用于搜索约会的文件夹。 |
| itemsPerPage | 页面中项目的数量 |
| itemOffset | 视图中下一个项目的偏移量 |

---

## ListAppointmentsByPage (7 of 8) {#listappointmentsbypage_7}

检索指定日历文件夹的约会页面

**Returns:** Returns page with appointments

```cpp
ListAppointmentsByPage(System::String folderUri, System::SharedPtr < Tools::Search::MailQuery > query, int32_t itemsPerPage)
```

| 参数 | 描述 |
| --- | --- |
| folderUri | 用于搜索约会的文件夹。 |
| 查询 | 表示约会搜索条件的 MailQuery。 |
| itemsPerPage | 页面中项目的数量 |

---

## ListAppointmentsByPage (8 of 8) {#listappointmentsbypage_8}

检索指定日历文件夹的约会页面

**Returns:** Returns page with appointments

```cpp
ListAppointmentsByPage(System::String folderUri, System::SharedPtr < Tools::Search::MailQuery > query, int32_t itemsPerPage, int32_t itemOffset)
```

| 参数 | 描述 |
| --- | --- |
| folderUri | 用于搜索约会的文件夹。 |
| 查询 | 表示约会搜索条件的 MailQuery。 |
| itemsPerPage | 页面中项目的数量 |
| itemOffset | 视图中下一个项目的偏移量 |

