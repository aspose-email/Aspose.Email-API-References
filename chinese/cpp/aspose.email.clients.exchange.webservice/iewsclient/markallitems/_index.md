---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::MarkAllItems 方法"
linktitle: "MarkAllItems"
articleTitle: "MarkAllItems"
second_title: "Aspose.Email for C++"
description: "标记指定文件夹中的所有项目。"
type: docs
weight: 1110
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/markallitems/
---

## MarkAllItems (1 of 3) {#markallitems_1}

标记指定文件夹中的所有项目。

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
MarkAllItems(bool read, bool suppressReadReceipts, const System::ArrayPtr< System::String > & folderIds)
```

| 参数 | 描述 |
| --- | --- |
| 已读 | 设置指定文件夹中消息的已读/未读状态。True 表示将文件夹中的消息标记为已读。False 表示将消息标记为未读。 |
| suppressReadReceipts | True 表示抑制发送消息的已读回执；否则为 false。 |
| folderIds | 用于处理的文件夹 URI 列表。 |

---

## MarkAllItems (2 of 3) {#markallitems_2}

标记指定文件夹中的所有项目。

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
MarkAllItems(bool read, bool suppressReadReceipts, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> folderIds)
```

| 参数 | 描述 |
| --- | --- |
| 已读 | 设置指定文件夹中消息的已读/未读状态。True 表示将文件夹中的消息标记为已读。False 表示将消息标记为未读。 |
| suppressReadReceipts | True 表示抑制发送消息的已读回执；否则为 false。 |
| folderIds | 用于处理的文件夹 URI 列表。 |

---

## MarkAllItems (3 of 3) {#markallitems_3}

标记指定文件夹中的所有项目。

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
MarkAllItems(bool read, const System::ArrayPtr< System::String > & folderIds)
```

| 参数 | 描述 |
| --- | --- |
| 已读 | 设置指定文件夹中消息的已读/未读状态。True 表示将文件夹中的消息标记为已读。False 表示将消息标记为未读。 |
| folderIds | 用于处理的文件夹 URI 列表。 |

