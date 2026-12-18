---
title: "Aspose::Email::Clients::Imap::ImapClient::ClientCapabilities 方法"
linktitle: "ClientCapabilities"
articleTitle: "ClientCapabilities"
second_title: "Aspose.Email for C++"
description: "通知服务器客户端支持哪些扩展。"
type: docs
weight: 530
url: /zh/cpp/aspose.email.clients.imap/imapclient/clientcapabilities/
---

## ClientCapabilities (1 of 2) {#clientcapabilities_1}

通知服务器客户端支持的扩展。请注意，此操作仅在服务器支持 RFC5161 时有效。更多信息请参见 https://tools.ietf.org/html/rfc5161

**Returns:** Returns array with capabilities which are supported by a server.

```cpp
ClientCapabilities(const System::ArrayPtr< System::String > & capabilityNames)
```

| 参数 | 描述 |
| --- | --- |
| capabilityNames | 客户端支持的功能数组 |

---

## ClientCapabilities (2 of 2) {#clientcapabilities_2}

通知服务器客户端支持的扩展。请注意，此操作仅在服务器支持 RFC5161 时有效。更多信息请参见 https://tools.ietf.org/html/rfc5161

**Returns:** Returns array with capabilities which are supported by a server.

```cpp
ClientCapabilities(System::SharedPtr < IConnection > connection, const System::ArrayPtr< System::String > & capabilityNames)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| capabilityNames | 客户端支持的功能数组 |

