---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::ListMessagesByPage 方法"
linktitle: "ListMessagesByPage"
articleTitle: "ListMessagesByPage"
second_title: "Aspose.Email for C++"
description: "列出指定文件夹中的消息。"
type: docs
weight: 1020
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/listmessagesbypage/
---

## ListMessagesByPage (1 of 7) {#listmessagesbypage_1}

列出指定文件夹中的消息。

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder.

```cpp
ListMessagesByPage(System::String folder, int32_t itemsPerPage)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 用于搜索消息的文件夹。 |
| itemsPerPage | 页面中项目的数量 |

---

## ListMessagesByPage (2 of 7) {#listmessagesbypage_2}

列出指定文件夹中的消息。

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder.

```cpp
ListMessagesByPage(System::String folder, int32_t itemsPerPage, int32_t offset)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 用于搜索消息的文件夹。 |
| itemsPerPage | 页面中项目的数量 |
| offset | 视图中下一页的偏移量 |

---

## ListMessagesByPage (3 of 7) {#listmessagesbypage_3}

列出指定文件夹中的消息。

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder.

```cpp
ListMessagesByPage(System::String folder, int32_t itemsPerPage, int32_t pageOffset, ExchangeListMessagesOptions options)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 用于搜索消息的文件夹。 |
| itemsPerPage | 页面中项目的数量 |
| pageOffset | 视图中下一个项目的偏移量 |
| 选项 | 指定列出的设置 |

---

## ListMessagesByPage (4 of 7) {#listmessagesbypage_4}

列出指定文件夹中的消息。

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder.

```cpp
ListMessagesByPage(System::String folder, System::SharedPtr < PageInfo > pageInfo)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 用于搜索消息的文件夹。 |
| pageInfo | 页面信息 |

---

## ListMessagesByPage (5 of 7) {#listmessagesbypage_5}

列出指定文件夹中的消息。

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder.

```cpp
ListMessagesByPage(System::String folder, System::SharedPtr < PageInfo > pageInfo, ExchangeListMessagesOptions options)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 用于搜索消息的文件夹。 |
| pageInfo | 页面信息 |
| 选项 | 指定列出的设置 |

---

## ListMessagesByPage (6 of 7) {#listmessagesbypage_6}

列出指定文件夹中的消息。

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder.

```cpp
ListMessagesByPage(System::String folder, System::SharedPtr < Tools::Search::MailQuery > query, int32_t itemsPerPage)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 用于搜索消息的文件夹。 |
| 查询 | 表示搜索条件的 MailQuery. |
| itemsPerPage | 页面中项目的数量 |

---

## ListMessagesByPage (7 of 7) {#listmessagesbypage_7}

列出指定文件夹中的消息。

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder.

```cpp
ListMessagesByPage(System::String folder, System::SharedPtr < Tools::Search::MailQuery > query, int32_t itemsPerPage, int32_t offset)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 用于搜索消息的文件夹。 |
| 查询 | 表示搜索条件的 MailQuery. |
| itemsPerPage | 页面中项目的数量 |
| offset | 视图中下一页的偏移量 |

