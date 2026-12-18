---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::CreateItem 方法"
linktitle: "CreateItem"
articleTitle: "CreateItem"
second_title: "Aspose.Email for C++"
description: "在默认项目文件夹中创建给定的项目。"
type: docs
weight: 180
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/createitem/
---

## CreateItem (1 of 2) {#createitem_1}

在默认项目文件夹中创建给定的项目。

**Returns:** The item Uri

```cpp
CreateItem(System::SharedPtr < Mapi::MapiMessageItemBase > item)
```

| 参数 | 描述 |
| --- | --- |
| 项 | 要创建的项。 |

---

## CreateItem (2 of 2) {#createitem_2}

在指定的文件夹中创建给定的项。

**Returns:** The item Uri

```cpp
CreateItem(System::String folderUri, System::SharedPtr < Mapi::MapiMessageItemBase > item)
```

| 参数 | 描述 |
| --- | --- |
| folderUri | 应在其创建项的文件夹 Uri。 |
| 项 | 要创建的项。 |

