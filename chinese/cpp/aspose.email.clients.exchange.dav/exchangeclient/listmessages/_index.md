---
title: "Aspose::Email::Clients::Exchange::Dav::ExchangeClient::ListMessages 方法"
linktitle: "ListMessages"
articleTitle: "ListMessages"
second_title: "Aspose.Email for C++"
description: "列出消息。"
type: docs
weight: 310
url: /zh/cpp/aspose.email.clients.exchange.dav/exchangeclient/listmessages/
---

## ListMessages (1 of 8) {#listmessages_1}

列出消息。

**Returns:** A ExchangeMessageInfoCollection

```cpp
ListMessages(System::String folder)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 文件夹。 |

---

## ListMessages (2 of 8) {#listmessages_2}

列出指定文件夹中的消息

**Returns:** A collection of message info

```cpp
ListMessages(System::String folder, bool recursive)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 文件夹 Uri |
| 递归 | 指示是否进行递归列出。 |

---

## ListMessages (3 of 8) {#listmessages_3}

列出指定文件夹中的邮件消息。

**Returns:** A ExchangeMessageInfoCollection collection.

```cpp
ListMessages(System::String folder, ExchangeListMessagesOptions options)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 文件夹 url |
| 选项 | 指定列出的设置 |

---

## ListMessages (4 of 8) {#listmessages_4}

列出消息。

**Returns:** A ExchangeMessageInfoCollection

```cpp
ListMessages(System::String folder, int32_t maxNumberOfMessages)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 文件夹。 |
| maxNumberOfMessages | 最大消息数 |

---

## ListMessages (5 of 8) {#listmessages_5}

列出指定文件夹中的消息

**Returns:** A collection of message info

```cpp
ListMessages(System::String folder, int32_t maxNumberOfMessages, ExchangeListMessagesOptions options)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 文件夹 Uri |
| maxNumberOfMessages | 最大消息数 |
| 选项 | 指定列出的设置 |

---

## ListMessages (6 of 8) {#listmessages_6}

列出消息。

**Returns:** The message info collection.

```cpp
ListMessages(System::String folder, System::SharedPtr < Tools::Search::MailQuery > query, bool recursive)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 包含消息的文件夹的 Uri。 |
| 查询 | 表示搜索条件的 MailQuery。 |
| 递归 | 指示是否进行递归列出。 |

---

## ListMessages (7 of 8) {#listmessages_7}

列出消息。

**Returns:** System::SharedPtr < ExchangeMessageInfoCollection > Aspose::Email::Clients::Exchange::Dav::

```cpp
ListMessages(System::String folder, System::String messageClass, bool recursive)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 文件夹。 |
| messageClass | 消息类。 |
| 递归 | 如果设置为 true [recursive]。 |

---

## ListMessages (8 of 8) {#listmessages_8}

列出消息。

**Returns:** System::SharedPtr < ExchangeMessageInfoCollection > Aspose::Email::Clients::Exchange::Dav::

```cpp
ListMessages(System::String folder, System::String query)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 文件夹。 |
| 查询 | 查询。 |

