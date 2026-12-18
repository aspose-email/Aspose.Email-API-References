---
title: "Aspose::Email::Clients::Google::FreebusyResponse::FreebusyResponse 构造函数"
linktitle: "FreebusyResponse"
articleTitle: "FreebusyResponse"
second_title: "Aspose.Email for C++"
description: "初始化 FreebusyResponse 类的新实例。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.google/freebusyresponse/freebusyresponse/
---

## FreebusyResponse (1 of 3) {#freebusyresponse_1}

初始化 FreebusyResponse 类的新实例。

**Returns:** Aspose::Email::Clients::Google::

```cpp
FreebusyResponse()
```

---

## FreebusyResponse (2 of 3) {#freebusyresponse_2}

初始化 FreebusyResponse 类的新实例。

**Returns:** Aspose::Email::Clients::Google::

```cpp
FreebusyResponse(System::DateTime timeMin, System::DateTime timeMax)
```

| 参数 | 描述 |
| --- | --- |
| timeMin | 查询区间的开始时间。 |
| timeMax | 查询区间的结束时间。 |

---

## FreebusyResponse (3 of 3) {#freebusyresponse_3}

初始化 FreebusyResponse 类的新实例。

**Returns:** Aspose::Email::Clients::Google::

```cpp
FreebusyResponse(System::DateTime timeMin, System::DateTime timeMax, System::SharedPtr < System::Collections::Generic::Dictionary< System::String, System::SharedPtr < FreebusyGroupInfo >>> groups, System::SharedPtr < System::Collections::Generic::Dictionary< System::String, System::SharedPtr < FreebusyCalendarInfo >>> calendars)
```

| 参数 | 描述 |
| --- | --- |
| timeMin | 查询区间的开始时间。 |
| timeMax | 查询区间的结束时间。 |
| groups | 组的展开。 |
| calendars | 日历的空闲/忙碌信息列表。 |

