---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::Send 方法"
linktitle: "发送"
articleTitle: "发送"
second_title: "Aspose.Email for C++"
description: "发送指定的消息。"
type: docs
weight: 1270
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/send/
---

## Send (1 of 3) {#send_1}

发送指定的消息。

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
Send(System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 该消息。 |

---

## Send (2 of 3) {#send_2}

发送该消息。

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
Send(System::SharedPtr < MailMessage > message, System::SharedPtr < Mapi::FollowUpOptions > messageOptions)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 要发送的 MailMessage。 |
| messageOptions | 用于表示使用跟进标记和投票按钮的附加选项的 FollowUpOptions。 |

---

## Send (3 of 3) {#send_3}

发送指定的消息

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
Send(System::String from, System::String to, System::String subject, System::String body)
```

| 参数 | 描述 |
| --- | --- |
| 发件人 | 发件人地址 |
| 到 | 收件人地址 |
| 主题 | 消息的主题 |
| 正文 | 消息的正文 |

