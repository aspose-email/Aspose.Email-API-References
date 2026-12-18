---
title: "Aspose::Email::Clients::Graph::IGraphClient::ListMessages 方法"
linktitle: "ListMessages"
articleTitle: "ListMessages"
second_title: "Aspose.Email for C++"
description: "列出父文件夹中的 MessageInfo。"
type: docs
weight: 450
url: /zh/cpp/aspose.email.clients.graph/igraphclient/listmessages/
---

## ListMessages (1 of 2) {#listmessages_1}

列出父文件夹中的 MessageInfo。

**Returns:** Returns list of MessageInfo of the folder

```cpp
ListMessages(System::String id, System::SharedPtr < ODataQueryBuilder > queryBuilder)
```

| 参数 | 描述 |
| --- | --- |
| id | 父文件夹 ID |
| queryBuilder | 用于过滤消息的可选 OData 查询构建器。 |

---

## ListMessages (2 of 2) {#listmessages_2}

列出父文件夹中的 MessageInfo。

**Returns:** Returns list of MessageInfo of the folder

```cpp
ListMessages(System::String id, System::SharedPtr < PageInfo > page, System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| id | 父文件夹 ID |
| 页 | 页面信息 |
| 查询 | 表示搜索查询的 MailQuery |

