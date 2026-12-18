---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::MarkAsJunk 方法"
linktitle: "MarkAsJunk"
articleTitle: "MarkAsJunk"
second_title: "Aspose.Email for C++"
description: "MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发送者。"
type: docs
weight: 1140
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/markasjunk/
---

## MarkAsJunk (1 of 5) {#markasjunk_1}

MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发送者。

**Returns:** Returns the array of message ID which are moved to the junk mail folder.

```cpp
MarkAsJunk(bool isJunk, bool moveItem, const System::ArrayPtr< System::String > & messageUriEn)
```

| 参数 | 描述 |
| --- | --- |
| isJunk | 指示消息是否被标记为垃圾邮件。如果值为 true，则将发件人添加到阻止列表。如果值为 false，则将发件人从阻止列表中移除。 |
| moveItem | 指示消息是否已移动到垃圾邮件文件夹。 |
| messageUriEn | 消息 URI 数组 |

---

## MarkAsJunk (2 of 5) {#markasjunk_2}

MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发送者。

**Returns:** Returns the array of message ID which are moved to the junk mail folder.

```cpp
MarkAsJunk(bool isJunk, bool moveItem, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageUriEn)
```

| 参数 | 描述 |
| --- | --- |
| isJunk | 指示消息是否被标记为垃圾邮件。如果值为 true，则将发件人添加到阻止列表。如果值为 false，则将发件人从阻止列表中移除。 |
| moveItem | 指示消息是否已移动到垃圾邮件文件夹。 |
| messageUriEn | 消息 URI 的枚举 |

---

## MarkAsJunk (3 of 5) {#markasjunk_3}

MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发送者。

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
MarkAsJunk(bool isJunk, bool moveItem, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageUriEn, System::ArrayPtr< System::String > & movedMessageIds, System::ArrayPtr< System::String > & failedMessageIds, System::ArrayPtr< System::String > & errorMessages)
```

| 参数 | 描述 |
| --- | --- |
| isJunk | 指示消息是否被标记为垃圾邮件。如果值为 true，则将发件人添加到阻止列表。如果值为 false，则将发件人从阻止列表中移除。 |
| moveItem | 指示消息是否已移动到垃圾邮件文件夹。 |
| messageUriEn | 消息 URI 的枚举 |
| movedMessageIds | 返回已移动到垃圾邮件文件夹的消息 ID 数组。 |
| failedMessageIds | 返回未移动到垃圾邮件文件夹的消息 ID 数组。 |
| errorMessages | 失败操作的错误信息 |

---

## MarkAsJunk (4 of 5) {#markasjunk_4}

MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发送者。

**Returns:** Returns the array of message ID which are moved to the junk mail folder.

```cpp
MarkAsJunk(bool isJunk, const System::ArrayPtr< System::String > & messageUriEn)
```

| 参数 | 描述 |
| --- | --- |
| isJunk | 指示消息是否被标记为垃圾邮件。如果值为 true，则将发件人添加到阻止列表。如果值为 false，则将发件人从阻止列表中移除。 |
| messageUriEn | 消息 URI 数组 |

---

## MarkAsJunk (5 of 5) {#markasjunk_5}

MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发送者。

**Returns:** Returns the item ID of the message marked as junk mail.

```cpp
MarkAsJunk(bool isJunk, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageUriEn)
```

| 参数 | 描述 |
| --- | --- |
| isJunk | 指示消息是否被标记为垃圾邮件。如果值为 true，则将发件人添加到阻止列表。如果值为 false，则将发件人从阻止列表中移除。 |
| messageUriEn | 消息 URI 的枚举 |

