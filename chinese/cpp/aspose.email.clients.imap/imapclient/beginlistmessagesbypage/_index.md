---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginListMessagesByPage 方法"
linktitle: "BeginListMessagesByPage"
articleTitle: "BeginListMessagesByPage"
second_title: "Aspose.Email for C++"
description: "开始异步获取消息列表"
type: docs
weight: 320
url: /zh/cpp/aspose.email.clients.imap/imapclient/beginlistmessagesbypage/
---

## BeginListMessagesByPage (1 of 2) {#beginlistmessagesbypage_1}

开始异步获取消息列表

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessagesByPage(int32_t itemsPerPage, int32_t pageOffset, System::SharedPtr < PageSettingsAsync > settings)
```

| 参数 | 描述 |
| --- | --- |
| itemsPerPage | 页面中项目的数量 |
| pageOffset | 视图中下一页的偏移量 |
| 设置 | 设置。 |

---

## BeginListMessagesByPage (2 of 2) {#beginlistmessagesbypage_2}

开始异步获取消息列表

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessagesByPage(System::SharedPtr < Tools::Search::MailQuery > query, System::SharedPtr < PageInfo > pageInfo, System::SharedPtr < PageSettingsAsync > settings)
```

| 参数 | 描述 |
| --- | --- |
| 查询 | 表示搜索查询的 MailQuery。 |
| pageInfo | 要检索的下一页。 |
| 设置 | 设置。 |

