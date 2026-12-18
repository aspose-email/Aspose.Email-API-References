---
title: "Aspose::Email::Clients::Exchange::Dav::ExchangeClient::MoveMessage method"
linktitle: "MoveMessage"
articleTitle: "MoveMessage"
second_title: "Aspose.Email for C++"
description: "移动该消息。"
type: docs
weight: 360
url: /zh/cpp/aspose.email.clients.exchange.dav/exchangeclient/movemessage/
---

## MoveMessage (1 of 4) {#movemessage_1}

移动该消息。

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
MoveMessage(System::SharedPtr < ExchangeMessageInfo > msgInfo, System::String destinationFolderUri)
```

| 参数 | 描述 |
| --- | --- |
| msgInfo | 表示从 Exchange Store 获取的电子邮件消息信息。 |
| destinationFolderUri | 目标文件夹的 URI。 |

---

## MoveMessage (2 of 4) {#movemessage_2}

移动该消息。

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
MoveMessage(System::SharedPtr < ExchangeMessageInfo > msgInfo, System::String destinationFolderUri, bool overwrite)
```

| 参数 | 描述 |
| --- | --- |
| msgInfo | 表示从 Exchange Store 获取的电子邮件消息信息。 |
| destinationFolderUri | 目标文件夹的 URI。 |
| overwrite | 指定服务器在处理 MOVE 操作时是否应覆盖现有消息。 |

---

## MoveMessage (3 of 4) {#movemessage_3}

移动该消息。

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
MoveMessage(System::String destinationFolderUri, bool overwrite, System::String messageUri)
```

| 参数 | 描述 |
| --- | --- |
| destinationFolderUri | 目标文件夹的 URI。 |
| overwrite | 指定服务器在处理 MOVE 操作时是否应覆盖现有消息。 |
| messageUri | 表示电子邮件消息的 uri。 |

---

## MoveMessage (4 of 4) {#movemessage_4}

移动该消息。

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
MoveMessage(System::String destinationFolderUri, System::String messageUri)
```

| 参数 | 描述 |
| --- | --- |
| destinationFolderUri | 目标文件夹的 URI。 |
| messageUri | 表示电子邮件消息的 uri。 |

