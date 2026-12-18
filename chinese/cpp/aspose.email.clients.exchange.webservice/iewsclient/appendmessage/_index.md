---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::AppendMessage 方法"
linktitle: "AppendMessage"
articleTitle: "AppendMessage"
second_title: "Aspose.Email for C++"
description: "将邮件上传到 Inbox 文件夹"
type: docs
weight: 30
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/appendmessage/
---

## AppendMessage (1 of 5) {#appendmessage_1}

将邮件上传到 Inbox 文件夹

**Returns:** An uri of created message

```cpp
AppendMessage(System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 要上传的消息 |

---

## AppendMessage (2 of 5) {#appendmessage_2}

将邮件上传到指定的文件夹

**Returns:** An uri of created message

```cpp
AppendMessage(System::SharedPtr < Mapi::MapiMessage > mapiMessage)
```

| 参数 | 描述 |
| --- | --- |
| mapiMessage | 要上传的消息 |

---

## AppendMessage (3 of 5) {#appendmessage_3}

将邮件上传到指定的文件夹

**Returns:** An uri of created message

```cpp
AppendMessage(System::SharedPtr < Mapi::MapiMessage > mapiMessage, bool markAsSent)
```

| 参数 | 描述 |
| --- | --- |
| mapiMessage | 要上传的消息 |
| markAsSent | 指示消息应作为已发送邮件还是草稿追加的值。 |

---

## AppendMessage (4 of 5) {#appendmessage_4}

将邮件上传到指定的文件夹

**Returns:** An uri of created message

```cpp
AppendMessage(System::String folderUri, System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| folderUri | 消息上传到的文件夹 URI. |
| 消息 | 要上传的消息 |

---

## AppendMessage (5 of 5) {#appendmessage_5}

将邮件上传到指定的文件夹

**Returns:** An uri of created message

```cpp
AppendMessage(System::String folderUri, System::SharedPtr < Mapi::MapiMessage > mapiMessage, bool markAsSent)
```

| 参数 | 描述 |
| --- | --- |
| folderUri | 消息上传到的文件夹 URI. |
| mapiMessage | 要上传的消息 |
| markAsSent | 指示消息应作为已发送邮件还是草稿追加的值。 |

