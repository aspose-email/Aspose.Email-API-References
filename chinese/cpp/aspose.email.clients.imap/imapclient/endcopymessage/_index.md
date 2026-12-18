---
title: "Aspose::Email::Clients::Imap::ImapClient::EndCopyMessage 方法"
linktitle: "EndCopyMessage"
articleTitle: "EndCopyMessage"
second_title: "Aspose.Email for C++"
description: "等待挂起的异步操作完成。"
type: docs
weight: 700
url: /zh/cpp/aspose.email.clients.imap/imapclient/endcopymessage/
---

## EndCopyMessage {#endcopymessage}

等待挂起的异步操作完成。

**Returns:** If server supports UIDPLUS extension returns unique id of the copied message, otherwise returns null Please, read more https://tools.ietf.org/html/rfc4315

```cpp
EndCopyMessage(System::SharedPtr < System::IAsyncResult > asyncResult)
```

| 参数 | 描述 |
| --- | --- |
| asyncResult | 对待等待的挂起异步请求的引用。 |

