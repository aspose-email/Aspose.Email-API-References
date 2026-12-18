---
title: "Aspose::Email::Attachment::Attachment 构造函数"
linktitle: "附件"
articleTitle: "附件"
second_title: "Aspose.Email for C++"
description: "初始化 Attachment 类的新实例。"
type: docs
weight: 10
url: /zh/cpp/aspose.email/attachment/attachment/
---

## Attachment (1 of 9) {#attachment_1}

初始化 Attachment 类的新实例。

**Returns:** Aspose::Email::

```cpp
Attachment(System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| fileName | 文件的名称。 |

---

## Attachment (2 of 9) {#attachment_2}

初始化 Attachment 类的新实例。

**Returns:** Aspose::Email::

```cpp
Attachment(System::String fileName, System::String mediaType)
```

| 参数 | 描述 |
| --- | --- |
| fileName | 文件的名称。 |
| mediaType | 类型媒体类型名称。 |

---

## Attachment (3 of 9) {#attachment_3}

初始化 Attachment 类的新实例。

**Returns:** Aspose::Email::

```cpp
Attachment(System::String fileName, System::SharedPtr < Aspose::Email::Mime::ContentType > contentType)
```

| 参数 | 描述 |
| --- | --- |
| fileName | 文件的名称。 |
| contentType | ContentType。 |

---

## Attachment (4 of 9) {#attachment_4}

初始化 Attachment 类的新实例。

**Returns:** Aspose::Email::

```cpp
Attachment(System::SharedPtr < System::IO::Stream > contentStream, System::String name)
```

| 参数 | 描述 |
| --- | --- |
| contentStream | 附件的内容流。 |
| 名称 | 附件名称。 |

---

## Attachment (5 of 9) {#attachment_5}

初始化 Attachment 类的新实例。

**Returns:** Aspose::Email::

```cpp
Attachment(System::SharedPtr < System::IO::Stream > contentStream, System::String name, System::String mediaType)
```

| 参数 | 描述 |
| --- | --- |
| contentStream | 附件的内容流。 |
| 名称 | 附件名称。 |
| mediaType | 媒体类型名称。 |

---

## Attachment (6 of 9) {#attachment_6}

初始化 Attachment 类的新实例。

**Returns:** Aspose::Email::

```cpp
Attachment(System::SharedPtr < System::IO::Stream > contentStream, System::SharedPtr < Aspose::Email::Mime::ContentType > contentType)
```

| 参数 | 描述 |
| --- | --- |
| contentStream | 附件的内容流。 |
| contentType | ContentType。 |

---

## Attachment (7 of 9) {#attachment_7}

**Returns:** Aspose::Email::

```cpp
Attachment()
```

---

## Attachment (8 of 9) {#attachment_8}

**Returns:** Aspose::Email::

```cpp
Attachment(System::SharedPtr < System::IO::MemoryStream > content, System::SharedPtr < Aspose::Email::Mime::ContentType > contentType, System::String name, System::String contentLocation, System::String contentId)
```

| 参数 | 描述 |
| --- | --- |
| 内容 |  |
| contentType |  |
| 名称 |  |
| contentLocation |  |
| contentId |  |

---

## Attachment (9 of 9) {#attachment_9}

初始化 Attachment 类的新实例。

**Returns:** Aspose::Email::

```cpp
Attachment(System::SharedPtr < Aspose::Email::Mime::MimePart > part)
```

| 参数 | 描述 |
| --- | --- |
| part | 附件 mime 部分 |

