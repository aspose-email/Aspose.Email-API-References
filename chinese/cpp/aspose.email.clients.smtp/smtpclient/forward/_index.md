---
title: "Aspose::Email::Clients::Smtp::SmtpClient::Forward 方法"
linktitle: "Forward"
articleTitle: "Forward"
second_title: "Aspose.Email for C++"
description: "将指定的消息转发给收件人"
type: docs
weight: 110
url: /zh/cpp/aspose.email.clients.smtp/smtpclient/forward/
---

## Forward (1 of 6) {#forward_1}

将指定的消息转发给收件人

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Forward(System::SharedPtr < IConnection > connection, System::String sender, System::SharedPtr < MailAddressCollection > recipients, System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 发件人 | 转发邮件的发件人。 |
| 收件人 | 转发消息的收件人。 |
| 消息 | 转发的消息。 |

---

## Forward (2 of 6) {#forward_2}

将指定的消息转发给收件人

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Forward(System::SharedPtr < IConnection > connection, System::String sender, System::SharedPtr < MailAddressCollection > recipients, System::SharedPtr < System::IO::Stream > messageStream)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 发件人 | 转发邮件的发件人。 |
| 收件人 | 转发消息的收件人。 |
| messageStream | 表示 eml 格式消息的流。 |

---

## Forward (3 of 6) {#forward_3}

将指定的消息转发给收件人

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Forward(System::SharedPtr < IConnection > connection, System::String sender, System::String recipient, System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 发件人 | 转发邮件的发件人。 |
| 收件人 | 转发消息的收件人。 |
| 消息 | 转发的消息。 |

---

## Forward (4 of 6) {#forward_4}

将指定的消息转发给收件人

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Forward(System::String sender, System::SharedPtr < MailAddressCollection > recipients, System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 发件人 | 转发邮件的发件人。 |
| 收件人 | 转发消息的收件人。 |
| 消息 | 转发的消息。 |

---

## Forward (5 of 6) {#forward_5}

将指定的消息转发给收件人

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Forward(System::String sender, System::SharedPtr < MailAddressCollection > recipients, System::SharedPtr < System::IO::Stream > messageStream)
```

| 参数 | 描述 |
| --- | --- |
| 发件人 | 转发邮件的发件人。 |
| 收件人 | 转发消息的收件人。 |
| messageStream | 表示 eml 格式消息的流。 |

---

## Forward (6 of 6) {#forward_6}

将指定的消息转发给收件人

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Forward(System::String sender, System::String recipient, System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 发件人 | 转发邮件的发件人。 |
| 收件人 | 转发消息的收件人。 |
| 消息 | 转发的消息。 |

