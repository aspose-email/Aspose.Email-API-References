---
title: "Aspose::Email::Clients::Exchange::Dav::ExchangeClient::SaveMessage 方法"
linktitle: "SaveMessage"
articleTitle: "SaveMessage"
second_title: "Aspose.Email for C++"
description: "保存该消息。"
type: docs
weight: 410
url: /zh/cpp/aspose.email.clients.exchange.dav/exchangeclient/savemessage/
---

## SaveMessage (1 of 2) {#savemessage_1}

保存该消息。

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
SaveMessage(System::String messageUri, System::SharedPtr < System::IO::Stream > stream)
```

| 参数 | 描述 |
| --- | --- |
| messageUri | 消息 URI。 |
| stream | 流。 |

---

## SaveMessage (2 of 2) {#savemessage_2}

将由 URI 指定的邮件消息保存到本地文件系统。邮件消息文件符合 RFC 822 标准格式（EML）。

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
SaveMessage(System::String messageUri, System::String path)
```

| 参数 | 描述 |
| --- | --- |
| messageUri | 邮件消息的 URI |
| path | 保存消息的目标路径 |

