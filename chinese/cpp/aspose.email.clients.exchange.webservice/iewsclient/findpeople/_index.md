---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::FindPeople 方法"
linktitle: "FindPeople"
articleTitle: "FindPeople"
second_title: "Aspose.Email for C++"
description: "查找位于服务器上指定用户个人邮箱中的联系人。"
type: docs
weight: 510
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/findpeople/
---

## FindPeople (1 of 2) {#findpeople_1}

查找位于服务器上指定用户个人邮箱中的联系人。

**Returns:** An array of Contact that represents contact information

```cpp
FindPeople(System::String folderUri, System::SharedPtr < Tools::Search::MailQuery > query, int32_t maxNumberOfItems)
```

| 参数 | 描述 |
| --- | --- |
| folderUri | 文件夹的 URI。 |
| 查询 | 表示联系人搜索条件的 MailQuery。 |
| maxNumberOfItems | 最大项目数。 |

---

## FindPeople (2 of 2) {#findpeople_2}

查找位于服务器全局地址列表 (GAL) 中的联系人。

**Returns:** An array of Contact that represents contact information

```cpp
FindPeople(System::String queryString, int32_t maxNumberOfItems)
```

| 参数 | 描述 |
| --- | --- |
| queryString | 表示联系人搜索条件。 |
| maxNumberOfItems | 最大项目数。 |

