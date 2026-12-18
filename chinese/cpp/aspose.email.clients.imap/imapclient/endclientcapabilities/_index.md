---
title: "Aspose::Email::Clients::Imap::ImapClient::EndClientCapabilities 方法"
linktitle: "EndClientCapabilities"
articleTitle: "EndClientCapabilities"
second_title: "Aspose.Email for C++"
description: "等待挂起的异步操作完成。"
type: docs
weight: 680
url: /zh/cpp/aspose.email.clients.imap/imapclient/endclientcapabilities/
---

## EndClientCapabilities {#endclientcapabilities}

等待挂起的异步操作完成。请注意，此操作仅在服务器支持 RFC5161 时有效。更多信息请参见 https://tools.ietf.org/html/rfc5161

**Returns:** Returns array with capabilities which are supported by a server.

```cpp
EndClientCapabilities(System::SharedPtr < System::IAsyncResult > asyncResult)
```

| 参数 | 描述 |
| --- | --- |
| asyncResult | 对待等待的挂起异步请求的引用。 |

