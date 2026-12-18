---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::ListMessages 方法"
linktitle: "ListMessages"
articleTitle: "ListMessages"
second_title: "Aspose.Email for C++"
description: "列出收件箱文件夹中的消息。"
type: docs
weight: 1010
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/listmessages/
---

## ListMessages (1 of 14) {#listmessages_1}

列出收件箱文件夹中的消息。

**Returns:** ExchangeMessageInfoCollection from inbox folder.

```cpp
ListMessages()
```

---

## ListMessages (2 of 14) {#listmessages_2}

列出指定文件夹中的消息。

**Returns:** ExchangeMessageInfoCollection that contains messages with.

```cpp
ListMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> iDs)
```

| 参数 | 描述 |
| --- | --- |
| iDs | 消息 ID 的枚举 |

---

## ListMessages (3 of 14) {#listmessages_3}

列出消息。

**Returns:** A ExchangeMessageInfoCollection

```cpp
ListMessages(System::String folder)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 文件夹。 |

---

## ListMessages (4 of 14) {#listmessages_4}

列出指定文件夹中的消息

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder

```cpp
ListMessages(System::String folder, bool recursive)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 用于搜索消息的文件夹 |
| 递归 | 指示是否进行递归列出 |

---

## ListMessages (5 of 14) {#listmessages_5}

列出消息。

**Returns:** A ExchangeMessageInfoCollection

```cpp
ListMessages(System::String folder, ExchangeListMessagesOptions options)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 文件夹。 |
| 选项 | 指定列出的设置 |

---

## ListMessages (6 of 14) {#listmessages_6}

列出指定文件夹中的消息

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder

```cpp
ListMessages(System::String folder, ExchangeListMessagesOptions options, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < Mapi::PropertyDescriptor >>> extendedProperties)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 用于搜索消息的文件夹 |
| 选项 | 指定列出的设置 |
| extendedProperties | 检索到的消息的扩展属性 |

---

## ListMessages (7 of 14) {#listmessages_7}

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

## ListMessages (8 of 14) {#listmessages_8}

列出消息。

**Returns:** A ExchangeMessageInfoCollection

```cpp
ListMessages(System::String folder, int32_t maxNumberOfMessages, ExchangeListMessagesOptions options)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 文件夹。 |
| maxNumberOfMessages | 最大消息数 |
| 选项 | 指定列出的设置 |

---

## ListMessages (9 of 14) {#listmessages_9}

列出消息。

**Returns:** A ExchangeMessageInfoCollection

```cpp
ListMessages(System::String folder, int32_t maxNumberOfMessages, System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 文件夹。 |
| extendedProperties | 检索到的消息的扩展属性 |

---

## ListMessages (10 of 14) {#listmessages_10}

列出指定文件夹中的消息。

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder.

```cpp
ListMessages(System::String folder, int32_t maxNumberOfMessages, System::SharedPtr < Tools::Search::MailQuery > query, bool recursive)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 用于搜索消息的文件夹。 |
| maxNumberOfMessages | 消息的最大数量。 |
| 查询 | 表示消息搜索条件的 MailQuery。 |
| 递归 | 指示是否进行递归列出。 |

---

## ListMessages (11 of 14) {#listmessages_11}

列出指定文件夹中的消息。

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder.

```cpp
ListMessages(System::String folder, System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 用于搜索消息的文件夹。 |
| 查询 | 表示消息搜索条件的 MailQuery。 |
| extendedProperties | 检索到的消息的扩展属性 |

---

## ListMessages (12 of 14) {#listmessages_12}

列出指定文件夹中的消息。

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder.

```cpp
ListMessages(System::String folder, System::SharedPtr < Tools::Search::MailQuery > query, bool recursive)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 用于搜索消息的文件夹。 |
| 查询 | 表示消息搜索条件的 MailQuery。 |
| 递归 | 指示是否进行递归列出。 |

---

## ListMessages (13 of 14) {#listmessages_13}

列出指定文件夹中的消息

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder

```cpp
ListMessages(System::String mailbox, System::String folder, bool recursive)
```

| 参数 | 描述 |
| --- | --- |
| 邮箱 | 用于初始化文件夹 ID 类的邮箱。 |
| 文件夹 | 用于搜索消息的文件夹 |
| 递归 | 指示是否进行递归列出 |

---

## ListMessages (14 of 14) {#listmessages_14}

列出指定文件夹中的消息。

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder.

```cpp
ListMessages(System::String mailbox, System::String folder, System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| 邮箱 | 用于初始化文件夹 ID 类的邮箱。 |
| 文件夹 | 用于搜索消息的文件夹。 |
| 查询 | 表示消息搜索条件的 MailQuery。 |

