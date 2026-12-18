---
title: "Aspose::Email::Clients::Smtp::SmtpClient::BeginSend 方法"
linktitle: "BeginSend"
articleTitle: "BeginSend"
second_title: "Aspose.Email for C++"
description: "请注意：此方法仅用于版本早于 4.5 的 .NET 框架。"
type: docs
weight: 30
url: /zh/cpp/aspose.email.clients.smtp/smtpclient/beginsend/
---

## BeginSend (1 of 26) {#beginsend_1}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(const System::ArrayPtr< System::SharedPtr < MailMessage >> & messages)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 表示要发送的电子邮件消息的 MailMessage 数组。 |

---

## BeginSend (2 of 26) {#beginsend_2}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, const System::ArrayPtr< System::SharedPtr < MailMessage >> & messages)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 消息 | 表示要发送的电子邮件消息的 MailMessage 数组。 |

---

## BeginSend (3 of 26) {#beginsend_3}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 消息 | 表示电子邮件消息 |

---

## BeginSend (4 of 26) {#beginsend_4}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::SharedPtr < MailMessage > message, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 消息 | 表示电子邮件消息 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginSend (5 of 26) {#beginsend_5}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::SharedPtr < MailMessage > message, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 消息 | 表示电子邮件消息 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginSend (6 of 26) {#beginsend_6}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 消息 | 表示要发送的电子邮件消息的 MailMessage 数组。 |

---

## BeginSend (7 of 26) {#beginsend_7}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 消息 | 表示要发送的电子邮件消息的 MailMessage 数组。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginSend (8 of 26) {#beginsend_8}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 消息 | 表示要发送的电子邮件消息的 MailMessage 数组。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginSend (9 of 26) {#beginsend_9}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::EventHandler< System::SharedPtr < MailMessageEventArgs >> messageSentDelegate)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 消息 | 表示要发送的电子邮件消息的 MailMessage 数组。 |
| messageSentDelegate | 引用在消息发送后要调用的方法。 |

---

## BeginSend (10 of 26) {#beginsend_10}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::EventHandler< System::SharedPtr < MailMessageEventArgs >> messageSentDelegate, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 消息 | 表示要发送的电子邮件消息的 MailMessage 数组。 |
| messageSentDelegate | 引用在消息发送后要调用的方法。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginSend (11 of 26) {#beginsend_11}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::EventHandler< System::SharedPtr < MailMessageEventArgs >> messageSentDelegate, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 消息 | 表示要发送的电子邮件消息的 MailMessage 数组。 |
| messageSentDelegate | 引用在消息发送后要调用的方法。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginSend (12 of 26) {#beginsend_12}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::String from, System::String recipients, System::String subject, System::String body)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 发件人 | 包含发件人地址的 String。 |
| 收件人 | 一个包含收件人地址的字符串。 |
| 主题 | 消息的主题。 |
| 正文 | 消息的正文。 |

---

## BeginSend (13 of 26) {#beginsend_13}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::String from, System::String recipients, System::String subject, System::String body, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 发件人 | 包含发件人地址的 String。 |
| 收件人 | 一个包含收件人地址的字符串。 |
| 主题 | 消息的主题。 |
| 正文 | 消息的正文。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginSend (14 of 26) {#beginsend_14}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::String from, System::String recipients, System::String subject, System::String body, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 发件人 | 包含发件人地址的 String。 |
| 收件人 | 一个包含收件人地址的字符串。 |
| 主题 | 消息的主题。 |
| 正文 | 消息的正文。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginSend (15 of 26) {#beginsend_15}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 表示电子邮件消息 |

---

## BeginSend (16 of 26) {#beginsend_16}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < MailMessage > message, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 表示电子邮件消息 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginSend (17 of 26) {#beginsend_17}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < MailMessage > message, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 表示电子邮件消息 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginSend (18 of 26) {#beginsend_18}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 表示要发送的电子邮件消息的 MailMessage 数组。 |

---

## BeginSend (19 of 26) {#beginsend_19}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 表示要发送的电子邮件消息的 MailMessage 数组。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginSend (20 of 26) {#beginsend_20}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 表示要发送的电子邮件消息的 MailMessage 数组。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginSend (21 of 26) {#beginsend_21}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::EventHandler< System::SharedPtr < MailMessageEventArgs >> messageSentDelegate)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 表示要发送的电子邮件消息的 MailMessage 数组。 |
| messageSentDelegate | 引用在消息发送后要调用的方法。 |

---

## BeginSend (22 of 26) {#beginsend_22}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::EventHandler< System::SharedPtr < MailMessageEventArgs >> messageSentDelegate, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 表示要发送的电子邮件消息的 MailMessage 数组。 |
| messageSentDelegate | 引用在消息发送后要调用的方法。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginSend (23 of 26) {#beginsend_23}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::EventHandler< System::SharedPtr < MailMessageEventArgs >> messageSentDelegate, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 表示要发送的电子邮件消息的 MailMessage 数组。 |
| messageSentDelegate | 引用在消息发送后要调用的方法。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginSend (24 of 26) {#beginsend_24}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::String from, System::String recipients, System::String subject, System::String body)
```

| 参数 | 描述 |
| --- | --- |
| 发件人 | 包含发件人地址的 String。 |
| 收件人 | 一个包含收件人地址的字符串。 |
| 主题 | 消息的主题。 |
| 正文 | 消息的正文。 |

---

## BeginSend (25 of 26) {#beginsend_25}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::String from, System::String recipients, System::String subject, System::String body, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 发件人 | 包含发件人地址的 String。 |
| 收件人 | 一个包含收件人地址的字符串。 |
| 主题 | 消息的主题。 |
| 正文 | 消息的正文。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginSend (26 of 26) {#beginsend_26}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::String from, System::String recipients, System::String subject, System::String body, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 发件人 | 包含发件人地址的 String。 |
| 收件人 | 一个包含收件人地址的字符串。 |
| 主题 | 消息的主题。 |
| 正文 | 消息的正文。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

