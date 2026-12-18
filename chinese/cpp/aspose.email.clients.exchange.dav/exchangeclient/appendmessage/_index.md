---
title: "Aspose::Email::Clients::Exchange::Dav::ExchangeClient::AppendMessage 方法"
linktitle: "AppendMessage"
articleTitle: "AppendMessage"
second_title: "Aspose.Email for C++"
description: "将邮件上传到指定的文件夹"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.exchange.dav/exchangeclient/appendmessage/
---

## AppendMessage (1 of 2) {#appendmessage_1}

将邮件上传到指定的文件夹

**Returns:** An uri of created message

```cpp
AppendMessage(System::String folder, System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 消息上传的文件夹 |
| 消息 | 要上传的消息 |

---

## AppendMessage (2 of 2) {#appendmessage_2}

将邮件上传到指定的文件夹

**Returns:** An uri of created message

```cpp
AppendMessage(System::String folder, System::SharedPtr < MailMessage > message, bool markAsSent)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 消息上传的文件夹的 URI |
| 消息 | 要上传的消息 |
| markAsSent | 指示消息应作为已发送邮件还是草稿追加的值。 |

