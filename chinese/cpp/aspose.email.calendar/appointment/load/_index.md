---
title: "Aspose::Email::Calendar::Appointment::Load 方法"
linktitle: "Load"
articleTitle: "Load"
second_title: "Aspose.Email for C++"
description: "从流中加载约会"
type: docs
weight: 390
url: /zh/cpp/aspose.email.calendar/appointment/load/
---

## Load (1 of 5) {#load_1}

从流中加载约会

**Returns:** A read Appointment

```cpp
Load(System::SharedPtr < System::IO::Stream > stream)
```

| 参数 | 描述 |
| --- | --- |
| stream | 用于加载的流 |

---

## Load (2 of 5) {#load_2}

从流中加载约会

**Returns:** A read Appointment

```cpp
Load(System::SharedPtr < System::IO::Stream > stream, bool applyLocalTimeZone)
```

| 参数 | 描述 |
| --- | --- |
| stream | 用于加载的流 |
| applyLocalTimeZone | 将时间转换为本地时区 |

---

## Load (3 of 5) {#load_3}

从流中加载约会

**Returns:** A read Appointment

```cpp
Load(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < AppointmentLoadOptions > options)
```

| 参数 | 描述 |
| --- | --- |
| stream | 用于加载的流 |
| 选项 | 表示约会加载选项 |

---

## Load (4 of 5) {#load_4}

从文件加载约会。支持的文件格式：iCalendar

**Returns:** A read Appointment

```cpp
Load(System::String filePath)
```

| 参数 | 描述 |
| --- | --- |
| filePath | 文件路径 |

---

## Load (5 of 5) {#load_5}

从文件加载约会。支持的文件格式：iCalendar

**Returns:** A read Appointment .

```cpp
Load(System::String filePath, System::SharedPtr < AppointmentLoadOptions > options)
```

| 参数 | 描述 |
| --- | --- |
| filePath | 文件路径。 |
| 选项 | 表示约会加载选项 AppointmentLoadOptions。 |

