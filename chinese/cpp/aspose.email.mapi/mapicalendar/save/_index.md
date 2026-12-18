---
title: "Aspose::Email::Mapi::MapiCalendar::Save 方法"
linktitle: "Save"
articleTitle: "Save"
second_title: "Aspose.Email for C++"
description: "使用默认保存选项将日历对象保存为 iCalendar 格式的文件"
type: docs
weight: 250
url: /zh/cpp/aspose.email.mapi/mapicalendar/save/
---

## Save (1 of 6) {#save_1}

使用默认保存选项将日历对象保存为 iCalendar 格式的文件

**Returns:** void Aspose::Email::Mapi::

```cpp
Save(System::SharedPtr < System::IO::Stream > stream)
```

| 参数 | 描述 |
| --- | --- |
| stream | 用于保存的流 |

---

## Save (2 of 6) {#save_2}

使用默认保存选项，将日历对象保存到流中，使用指定的格式

**Returns:** void Aspose::Email::Mapi::

```cpp
Save(System::SharedPtr < System::IO::Stream > stream, Calendar::AppointmentSaveFormat saveFormat)
```

| 参数 | 描述 |
| --- | --- |
| stream | 用于保存的流 |
| saveFormat | 保存格式 |

---

## Save (3 of 6) {#save_3}

使用指定的保存选项，将日历保存到流中

**Returns:** void Aspose::Email::Mapi::

```cpp
Save(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < MapiCalendarSaveOptions > saveOptions)
```

| 参数 | 描述 |
| --- | --- |
| stream | 用于保存的流 |
| saveOptions | 保存选项 |

---

## Save (4 of 6) {#save_4}

使用默认保存选项将日历对象保存为 iCalendar 格式的文件

**Returns:** void Aspose::Email::Mapi::

```cpp
Save(System::String filePath)
```

| 参数 | 描述 |
| --- | --- |
| filePath | 文件路径 |

---

## Save (5 of 6) {#save_5}

使用默认保存选项，将日历对象保存到文件中，使用指定的格式

**Returns:** void Aspose::Email::Mapi::

```cpp
Save(System::String filePath, Calendar::AppointmentSaveFormat saveFormat)
```

| 参数 | 描述 |
| --- | --- |
| filePath | 文件路径 |
| saveFormat | 保存格式 |

---

## Save (6 of 6) {#save_6}

使用默认保存选项，将日历对象保存到文件中，使用指定的格式

**Returns:** void Aspose::Email::Mapi::

```cpp
Save(System::String filePath, System::SharedPtr < MapiCalendarSaveOptions > saveOptions)
```

| 参数 | 描述 |
| --- | --- |
| filePath | 文件路径 |
| saveOptions | 保存选项 |

