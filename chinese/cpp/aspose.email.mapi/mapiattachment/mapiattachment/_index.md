---
title: "Aspose::Email::Mapi::MapiAttachment::MapiAttachment 构造函数"
linktitle: "MapiAttachment"
articleTitle: "MapiAttachment"
second_title: "Aspose.Email for C++"
description: "初始化 MapiAttachment 类的新实例。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi/mapiattachment/mapiattachment/
---

## MapiAttachment (1 of 8) {#mapiattachment_1}

初始化 MapiAttachment 类的新实例。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiAttachment()
```

---

## MapiAttachment (2 of 8) {#mapiattachment_2}

初始化 MapiAttachment 类的新实例。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiAttachment(System::String itemId, System::String attachName, System::ArrayPtr< uint8_t > attachData, int32_t count)
```

| 参数 | 描述 |
| --- | --- |
| itemId | 附件 ID |
| attachName | 附件的名称。 |
| attachData | 附件数据。 |
| 计数 | 附件数量。 |

---

## MapiAttachment (3 of 8) {#mapiattachment_3}

初始化 MapiAttachment 类的新实例。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiAttachment(System::String itemId, System::String attachName, System::ArrayPtr< uint8_t > attachData, System::String mediaType, int32_t count)
```

| 参数 | 描述 |
| --- | --- |
| itemId | 附件 ID |
| attachName | 附件的名称。 |
| attachData | 附件数据。 |
| mediaType | 媒体类型名称。 |
| 计数 | 附件数量。 |

---

## MapiAttachment (4 of 8) {#mapiattachment_4}

初始化 MapiAttachment 类的新实例。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiAttachment(System::String attachName, System::ArrayPtr< uint8_t > attachData, int32_t count, OutlookMessageFormat format, bool preserveDates, int32_t codePage)
```

| 参数 | 描述 |
| --- | --- |
| attachName | 附件的名称。 |
| attachData | 附件数据。 |
| 计数 | 计数。 |
| format | 格式。 |
| preserveDates | 如果设置为 true [preserve dates]。 |
| codePage |  |

---

## MapiAttachment (5 of 8) {#mapiattachment_5}

初始化 MapiAttachment 类的新实例。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiAttachment(System::String attachName, System::SharedPtr < MapiMessageItemBase > attachMsg, int32_t count, OutlookMessageFormat format, bool preserveDates, int32_t codePage)
```

| 参数 | 描述 |
| --- | --- |
| attachName | 附件的名称。 |
| attachMsg |  |
| 计数 | 计数。 |
| format | 格式。 |
| preserveDates | 如果设置为 true [preserve dates]。 |
| codePage |  |

---

## MapiAttachment (6 of 8) {#mapiattachment_6}

初始化 MapiAttachment 类的新实例。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiAttachment(System::String attachName, System::String attachContentId, System::ArrayPtr< uint8_t > attachData, int32_t count, OutlookMessageFormat format, bool preserveDates)
```

| 参数 | 描述 |
| --- | --- |
| attachName | 附件的名称。 |
| attachContentId | 附件的 ContentId。 |
| attachData | 附件数据。 |
| 计数 | 计数。 |
| format | 格式。 |
| preserveDates | 如果设置为 true [preserve dates]。 |

---

## MapiAttachment (7 of 8) {#mapiattachment_7}

初始化 MapiAttachment 类的新实例。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiAttachment(System::String attachName, System::SharedPtr < MapiMessage > attachMsg, int32_t count, OutlookMessageFormat format, bool preserveDates)
```

| 参数 | 描述 |
| --- | --- |
| attachName | 附件的名称。 |
| attachMsg | 将要附加的 mapi 消息。 |
| 计数 | 计数。 |
| format | 格式。 |
| preserveDates | 如果设置为 true [preserve dates]。 |

---

## MapiAttachment (8 of 8) {#mapiattachment_8}

**Returns:** Aspose::Email::Mapi::

```cpp
MapiAttachment(System::SharedPtr < ReferenceAttachment > refAttach, int32_t codePage, int32_t count, OutlookMessageFormat format, bool preserveDates)
```

| 参数 | 描述 |
| --- | --- |
| refAttach |  |
| codePage |  |
| 计数 |  |
| format |  |
| preserveDates |  |

