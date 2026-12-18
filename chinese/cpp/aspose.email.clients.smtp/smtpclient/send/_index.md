---
title: "Aspose::Email::Clients::Smtp::SmtpClient::Send 方法"
linktitle: "发送"
articleTitle: "发送"
second_title: "Aspose.Email for C++"
description: "发送指定的消息。"
type: docs
weight: 230
url: /zh/cpp/aspose.email.clients.smtp/smtpclient/send/
---

## Send (1 of 10) {#send_1}

发送指定的消息。

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Send(const System::ArrayPtr< System::SharedPtr < MailMessage >> & messages)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 表示要发送的电子邮件消息的 MailMessage 数组。 |

---

## Send (2 of 10) {#send_2}

发送指定的消息。

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Send(System::SharedPtr < IConnection > connection, const System::ArrayPtr< System::SharedPtr < MailMessage >> & messages)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 消息 | 表示要发送的电子邮件消息的 MailMessage 数组。 |

---

## Send (3 of 10) {#send_3}

发送指定的消息。

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Send(System::SharedPtr < IConnection > connection, System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 消息 | 表示电子邮件的 MailMessage。 |

---

## Send (4 of 10) {#send_4}

发送指定的消息集合。

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Send(System::SharedPtr < IConnection > connection, System::SharedPtr < MailMessageCollection > messages)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 消息 | 消息集合。 |

---

## Send (5 of 10) {#send_5}

发送指定的消息。

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Send(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 消息 | 支持消息迭代的 IEnumerator。 |

---

## Send (6 of 10) {#send_6}

创建并发送指定的消息。

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Send(System::SharedPtr < IConnection > connection, System::String from, System::String recipients, System::String subject, System::String body)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 发件人 | 包含发件人地址的 String。 |
| 收件人 | 一个包含收件人地址的字符串。 |
| 主题 | 消息的主题。 |
| 正文 | 消息的正文。 |

---

## Send (7 of 10) {#send_7}

发送指定的消息。

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Send(System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 表示电子邮件的 MailMessage。 |

---

## Send (8 of 10) {#send_8}

发送指定的消息集合。

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Send(System::SharedPtr < MailMessageCollection > messages)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 消息集合。 |

---

## Send (9 of 10) {#send_9}

发送指定的消息。

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Send(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 支持消息迭代的 IEnumerator。 |

---

## Send (10 of 10) {#send_10}

创建并发送指定的消息。

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Send(System::String from, System::String recipients, System::String subject, System::String body)
```

| 参数 | 描述 |
| --- | --- |
| 发件人 | 包含发件人地址的 String。 |
| 收件人 | 一个包含收件人地址的字符串。 |
| 主题 | 消息的主题。 |
| 正文 | 消息的正文。 |

