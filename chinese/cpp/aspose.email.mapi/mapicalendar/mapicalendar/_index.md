---
title: "Aspose::Email::Mapi::MapiCalendar::MapiCalendar 构造函数"
linktitle: "MapiCalendar"
articleTitle: "MapiCalendar"
second_title: "Aspose.Email for C++"
description: "初始化 MapiCalendar 类的新实例"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi/mapicalendar/mapicalendar/
---

## MapiCalendar (1 of 8) {#mapicalendar_1}

初始化 MapiCalendar 类的新实例

**Returns:** Aspose::Email::Mapi::

```cpp
MapiCalendar()
```

---

## MapiCalendar (2 of 8) {#mapicalendar_2}

初始化 MapiCalendar 类的新实例。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiCalendar(System::String location, System::String summary, System::String description, System::DateTime startDate, System::DateTime endDate)
```

| 参数 | 描述 |
| --- | --- |
| 位置 | 约会地点。 |
| 摘要 | 约会摘要。 |
| 描述 | 约会描述。 |
| startDate | 开始日期。 |
| endDate | 结束日期。 |

---

## MapiCalendar (3 of 8) {#mapicalendar_3}

初始化 MapiCalendar 类的新实例。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiCalendar(System::String location, System::DateTime startDate, System::DateTime endDate, System::String organizer, System::SharedPtr < MapiRecipientCollection > attendees)
```

| 参数 | 描述 |
| --- | --- |
| 位置 | 会议地点。 |
| startDate | 开始日期。 |
| endDate | 结束日期。 |
| 组织者 | 会议组织者地址。 |
| 与会者 | 会议出席者。 |

---

## MapiCalendar (4 of 8) {#mapicalendar_4}

初始化 MapiCalendar 类的新实例。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiCalendar(System::String location, System::String summary, System::String description, System::DateTime startDate, System::DateTime endDate, System::String organizer, System::SharedPtr < MapiRecipientCollection > attendees)
```

| 参数 | 描述 |
| --- | --- |
| 位置 | 会议地点。 |
| 摘要 | 会议摘要。 |
| 描述 | 会议描述。 |
| startDate | 开始日期。 |
| endDate | 结束日期。 |
| 组织者 | 会议组织者地址。 |
| 与会者 | 会议出席者。 |

---

## MapiCalendar (5 of 8) {#mapicalendar_5}

初始化 MapiCalendar 类的新实例。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiCalendar(System::String location, System::String summary, System::String description, System::DateTime startDate, System::DateTime endDate, System::SharedPtr < MapiElectronicAddress > organizer, System::SharedPtr < MapiRecipientCollection > attendees)
```

| 参数 | 描述 |
| --- | --- |
| 位置 | 会议地点。 |
| 摘要 | 会议摘要。 |
| 描述 | 会议描述。 |
| startDate | 开始日期。 |
| endDate | 结束日期。 |
| 组织者 | 会议组织者。 |
| 与会者 | 会议出席者。 |

---

## MapiCalendar (6 of 8) {#mapicalendar_6}

初始化 MapiCalendar 类的新实例

**Returns:** Aspose::Email::Mapi::

```cpp
MapiCalendar(System::SharedPtr < MapiMessage > msg)
```

| 参数 | 描述 |
| --- | --- |
| msg | MapiMessage，其类名为 IPM.Appointment，或以 IPM.Appointment 开头，或 IPM.Schedule.meeting。 |

---

## MapiCalendar (7 of 8) {#mapicalendar_7}

**Returns:** Aspose::Email::Mapi::

```cpp
MapiCalendar(System::SharedPtr < MapiMessageItemBase > msg, bool checkMessageClass)
```

| 参数 | 描述 |
| --- | --- |
| msg |  |
| checkMessageClass |  |

---

## MapiCalendar (8 of 8) {#mapicalendar_8}

**Returns:** Aspose::Email::Mapi::

```cpp
MapiCalendar(int64_t storeSupportMask)
```

| 参数 | 描述 |
| --- | --- |
| storeSupportMask |  |

