---
title: "Aspose::Email::Clients::Smtp::SmtpClient::BeginForward 方法"
linktitle: "BeginForward"
articleTitle: "BeginForward"
second_title: "Aspose.Email for C++"
description: "请注意：此方法仅用于版本早于 4.5 的 .NET 框架。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.smtp/smtpclient/beginforward/
---

## BeginForward (1 of 13) {#beginforward_1}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::SharedPtr < IConnection > connection, System::String sender, System::SharedPtr < MailAddressCollection > recipients, System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 发件人 | 转发邮件的发件人。 |
| 收件人 | 转发消息的收件人。 |
| 消息 | 转发的消息。 |

---

## BeginForward (2 of 13) {#beginforward_2}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::SharedPtr < IConnection > connection, System::String sender, System::SharedPtr < MailAddressCollection > recipients, System::SharedPtr < MailMessage > message, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 发件人 | 转发邮件的发件人。 |
| 收件人 | 转发消息的收件人。 |
| 消息 | 转发的消息。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginForward (3 of 13) {#beginforward_3}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::SharedPtr < IConnection > connection, System::String sender, System::SharedPtr < MailAddressCollection > recipients, System::SharedPtr < MailMessage > message, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 发件人 | 转发邮件的发件人。 |
| 收件人 | 转发消息的收件人。 |
| 消息 | 转发的消息。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginForward (4 of 13) {#beginforward_4}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::SharedPtr < IConnection > connection, System::String sender, System::SharedPtr < MailAddressCollection > recipients, System::SharedPtr < System::IO::Stream > messageStream, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 发件人 | 转发邮件的发件人。 |
| 收件人 | 转发消息的收件人。 |
| messageStream | 表示 eml 格式消息的流。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginForward (5 of 13) {#beginforward_5}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::SharedPtr < IConnection > connection, System::String sender, System::String recipient, System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 发件人 | 转发邮件的发件人。 |
| 收件人 | 转发消息的收件人。 |
| 消息 | 转发的消息。 |

---

## BeginForward (6 of 13) {#beginforward_6}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::SharedPtr < IConnection > connection, System::String sender, System::String recipient, System::SharedPtr < MailMessage > message, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 发件人 | 转发邮件的发件人。 |
| 收件人 | 转发消息的收件人。 |
| 消息 | 转发的消息。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginForward (7 of 13) {#beginforward_7}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::SharedPtr < IConnection > connection, System::String sender, System::String recipient, System::SharedPtr < MailMessage > message, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 发件人 | 转发邮件的发件人。 |
| 收件人 | 转发消息的收件人。 |
| 消息 | 转发的消息。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginForward (8 of 13) {#beginforward_8}

异步开始转发电子邮件。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::String sender, System::SharedPtr < MailAddressCollection > recipients, System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 发件人 | 转发邮件的发件人。 |
| 收件人 | 转发消息的收件人。 |
| 消息 | 转发的消息。 |

---

## BeginForward (9 of 13) {#beginforward_9}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::String sender, System::SharedPtr < MailAddressCollection > recipients, System::SharedPtr < MailMessage > message, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 发件人 | 转发邮件的发件人。 |
| 收件人 | 转发消息的收件人。 |
| 消息 | 转发的消息。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginForward (10 of 13) {#beginforward_10}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::String sender, System::SharedPtr < MailAddressCollection > recipients, System::SharedPtr < MailMessage > message, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 发件人 | 转发邮件的发件人。 |
| 收件人 | 转发消息的收件人。 |
| 消息 | 转发的消息。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginForward (11 of 13) {#beginforward_11}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::String sender, System::String recipient, System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 发件人 | 转发邮件的发件人。 |
| 收件人 | 转发消息的收件人。 |
| 消息 | 转发的消息。 |

---

## BeginForward (12 of 13) {#beginforward_12}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::String sender, System::String recipient, System::SharedPtr < MailMessage > message, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 发件人 | 转发邮件的发件人。 |
| 收件人 | 转发消息的收件人。 |
| 消息 | 转发的消息。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginForward (13 of 13) {#beginforward_13}

请注意：此方法仅用于版本早于 4.5 的 .NET 框架。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::String sender, System::String recipient, System::SharedPtr < MailMessage > message, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 发件人 | 转发邮件的发件人。 |
| 收件人 | 转发消息的收件人。 |
| 消息 | 转发的消息。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

