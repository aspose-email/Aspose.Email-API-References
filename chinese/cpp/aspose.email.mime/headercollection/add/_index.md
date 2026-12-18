---
title: "Aspose::Email::Mime::HeaderCollection::Add 方法"
linktitle: "添加"
articleTitle: "添加"
second_title: "Aspose.Email for C++"
description: "向集合中添加标头。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mime/headercollection/add/
---

## Add (1 of 4) {#add_1}

向集合中添加标头。

**Returns:** void Aspose::Email::Mime::

```cpp
Add(const System::SharedPtr < HeaderCollection > & c)
```

| 参数 | 描述 |
| --- | --- |
| c | 用于添加的 HeaderCollection。 |

---

## Add (2 of 4) {#add_2}

添加标头而不带值

**Returns:** void Aspose::Email::Mime::

```cpp
Add(const System::String & item)
```

| 参数 | 描述 |
| --- | --- |
| 项 |  |

---

## Add (3 of 4) {#add_3}

向集合添加标头

**Returns:** void Aspose::Email::Mime::

```cpp
Add(System::SharedPtr < RawMimeHeader > header, System::SharedPtr < System::Text::Encoding > preferredEncoding)
```

| 参数 | 描述 |
| --- | --- |
| header | 包含标头键和原始标头值的 RawMimeHeader |
| preferredEncoding | 首选文本编码 |

---

## Add (4 of 4) {#add_4}

添加标头。

**Returns:** void Aspose::Email::Mime::

```cpp
Add(System::String name, System::String value)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 标头名称。 |
| 值 | 标头值。 |

