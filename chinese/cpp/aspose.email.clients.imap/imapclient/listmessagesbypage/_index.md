---
title: "Aspose::Email::Clients::Imap::ImapClient::ListMessagesByPage 方法"
linktitle: "ListMessagesByPage"
articleTitle: "ListMessagesByPage"
second_title: "Aspose.Email for C++"
description: "获取邮件列表"
type: docs
weight: 1600
url: /zh/cpp/aspose.email.clients.imap/imapclient/listmessagesbypage/
---

## ListMessagesByPage (1 of 4) {#listmessagesbypage_1}

获取邮件列表

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
ListMessagesByPage(int32_t itemsPerPage, int32_t pageOffset, System::SharedPtr < PageSettings > settings)
```

| 参数 | 描述 |
| --- | --- |
| itemsPerPage | 页面中项目的数量 |
| pageOffset | 视图中下一页的偏移量 |
| 设置 | 设置。 |

---

## ListMessagesByPage (2 of 4) {#listmessagesbypage_2}

获取邮件列表

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
ListMessagesByPage(int32_t itemsPerPage, System::SharedPtr < PageSettings > settings)
```

| 参数 | 描述 |
| --- | --- |
| itemsPerPage | 页面中项目的数量 |
| 设置 | 设置。 |

---

## ListMessagesByPage (3 of 4) {#listmessagesbypage_3}

获取邮件列表

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
ListMessagesByPage(System::SharedPtr < PageInfo > pageInfo, System::SharedPtr < PageSettings > settings)
```

| 参数 | 描述 |
| --- | --- |
| pageInfo | 要检索的下一页。 |
| 设置 | 设置。 |

---

## ListMessagesByPage (4 of 4) {#listmessagesbypage_4}

获取邮件列表

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
ListMessagesByPage(System::SharedPtr < Tools::Search::MailQuery > query, System::SharedPtr < PageInfo > pageInfo, System::SharedPtr < PageSettings > settings)
```

| 参数 | 描述 |
| --- | --- |
| 查询 | 表示搜索查询的 MailQuery。 |
| pageInfo | 要检索的下一页。 |
| 设置 | 设置。 |

