---
title: "Aspose::Email::Clients::Google::FreebusyQuery::FreebusyQuery 构造函数"
linktitle: "FreebusyQuery"
articleTitle: "FreebusyQuery"
second_title: "Aspose.Email for C++"
description: "初始化 FreebusyQuery 类的新实例。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.google/freebusyquery/freebusyquery/
---

## FreebusyQuery (1 of 7) {#freebusyquery_1}

初始化 FreebusyQuery 类的新实例。

**Returns:** Aspose::Email::Clients::Google::

```cpp
FreebusyQuery()
```

---

## FreebusyQuery (2 of 7) {#freebusyquery_2}

初始化 FreebusyQuery 类的新实例。

**Returns:** Aspose::Email::Clients::Google::

```cpp
FreebusyQuery(System::DateTime timeMin, System::DateTime timeMax, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> items)
```

| 参数 | 描述 |
| --- | --- |
| timeMin | 查询区间的结束时间。 |
| timeMax | 查询区间的结束时间。 |
| 项目 | 要查询的日历和/或组的列表。包含日历或组的标识符。 |

---

## FreebusyQuery (3 of 7) {#freebusyquery_3}

初始化 FreebusyQuery 类的新实例。

**Returns:** Aspose::Email::Clients::Google::

```cpp
FreebusyQuery(System::DateTime timeMin, System::DateTime timeMax, System::String timeZone, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> items)
```

| 参数 | 描述 |
| --- | --- |
| timeMin | 查询区间的结束时间。 |
| timeMax | 查询区间的结束时间。 |
| timeZone | 响应中使用的时区。可选。默认是 UTC。 |
| 项目 | 要查询的日历和/或组的列表。包含日历或组的标识符。 |

---

## FreebusyQuery (4 of 7) {#freebusyquery_4}

初始化 FreebusyQuery 类的新实例。

**Returns:** Aspose::Email::Clients::Google::

```cpp
FreebusyQuery(System::DateTime timeMin, System::DateTime timeMax, System::String timeZone, System::Nullable< int32_t > groupExpansionMax, System::Nullable< int32_t > calendarExpansionMax, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> items)
```

| 参数 | 描述 |
| --- | --- |
| timeMin | 查询区间的结束时间。 |
| timeMax | 查询区间的结束时间。 |
| timeZone | 响应中使用的时区。可选。默认是 UTC。 |
| groupExpansionMax | 单个组可提供的日历标识符的最大数量。可选。若组成员超过此值，将返回错误。 |
| calendarExpansionMax | 要提供 FreeBusy 信息的日历的最大数量。可选。 |
| 项目 | 要查询的日历和/或组的列表。包含日历或组的标识符。 |

---

## FreebusyQuery (5 of 7) {#freebusyquery_5}

初始化 FreebusyQuery 类的新实例。

**Returns:** Aspose::Email::Clients::Google::

```cpp
FreebusyQuery(System::DateTime timeMin, System::DateTime timeMax, const System::ArrayPtr< System::String > & items)
```

| 参数 | 描述 |
| --- | --- |
| timeMin | 查询区间的结束时间。 |
| timeMax | 查询区间的结束时间。 |
| 项目 | 要查询的日历和/或组的列表。包含日历或组的标识符。 |

---

## FreebusyQuery (6 of 7) {#freebusyquery_6}

初始化 FreebusyQuery 类的新实例。

**Returns:** Aspose::Email::Clients::Google::

```cpp
FreebusyQuery(System::DateTime timeMin, System::DateTime timeMax, System::String timeZone, const System::ArrayPtr< System::String > & items)
```

| 参数 | 描述 |
| --- | --- |
| timeMin | 查询区间的结束时间。 |
| timeMax | 查询区间的结束时间。 |
| timeZone | 响应中使用的时区。可选。默认是 UTC。 |
| 项目 | 要查询的日历和/或组的列表。包含日历或组的标识符。 |

---

## FreebusyQuery (7 of 7) {#freebusyquery_7}

初始化 FreebusyQuery 类的新实例。

**Returns:** Aspose::Email::Clients::Google::

```cpp
FreebusyQuery(System::DateTime timeMin, System::DateTime timeMax, System::String timeZone, System::Nullable< int32_t > groupExpansionMax, System::Nullable< int32_t > calendarExpansionMax, const System::ArrayPtr< System::String > & items)
```

| 参数 | 描述 |
| --- | --- |
| timeMin | 查询区间的结束时间。 |
| timeMax | 查询区间的结束时间。 |
| timeZone | 响应中使用的时区。可选。默认是 UTC。 |
| groupExpansionMax | 单个组可提供的日历标识符的最大数量。可选。若组成员超过此值，将返回错误。 |
| calendarExpansionMax | 要提供 FreeBusy 信息的日历的最大数量。可选。 |
| 项目 | 要查询的日历和/或组的列表。包含日历或组的标识符。 |

