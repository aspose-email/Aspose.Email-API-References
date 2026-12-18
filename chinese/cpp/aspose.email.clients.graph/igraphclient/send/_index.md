---
title: "Aspose::Email::Clients::Graph::IGraphClient::Send 方法"
linktitle: "发送"
articleTitle: "发送"
second_title: "Aspose.Email for C++"
description: "发送电子邮件消息"
type: docs
weight: 530
url: /zh/cpp/aspose.email.clients.graph/igraphclient/send/
---

## Send (1 of 4) {#send_1}

发送电子邮件消息

**Returns:** virtual void Aspose::Email::Clients::Graph::

```cpp
Send(System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | MailMessage Aspose::Email::MailMessage 用于发送 |

---

## Send (2 of 4) {#send_2}

发送电子邮件消息

**Returns:** virtual void Aspose::Email::Clients::Graph::

```cpp
Send(System::SharedPtr < Mapi::MapiMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 要发送的 Mapi 消息 |

---

## Send (3 of 4) {#send_3}

发送电子邮件消息

**Returns:** virtual void Aspose::Email::Clients::Graph::

```cpp
Send(System::SharedPtr < Mapi::MapiMessage > message, bool saveToSentItems)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 要发送的 Mapi 消息 |
| saveToSentItems | 指示是否将消息保存到已发送项。 |

---

## Send (4 of 4) {#send_4}

在草稿文件夹中发送消息。草稿消息可以是新建草稿、回复草稿、全部回复草稿或转发草稿。然后该消息会被保存到已发送项文件夹。

**Returns:** virtual void Aspose::Email::Clients::Graph::

```cpp
Send(System::String itemId)
```

| 参数 | 描述 |
| --- | --- |
| itemId | 草稿消息的项目 ID |

