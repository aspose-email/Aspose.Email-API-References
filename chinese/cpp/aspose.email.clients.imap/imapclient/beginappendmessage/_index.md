---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginAppendMessage 方法"
linktitle: "BeginAppendMessage"
articleTitle: "BeginAppendMessage"
second_title: "Aspose.Email for C++"
description: "开始将消息追加到指定文件夹的末尾；如果未指定当前文件夹，则使用默认文件夹。"
type: docs
weight: 60
url: /zh/cpp/aspose.email.clients.imap/imapclient/beginappendmessage/
---

## BeginAppendMessage (1 of 16) {#beginappendmessage_1}

开始将消息追加到指定文件夹的末尾；如果未指定当前文件夹，则使用默认文件夹。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::SharedPtr < IConnection > connection, System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 消息 | 要上传的邮件 |

---

## BeginAppendMessage (2 of 16) {#beginappendmessage_2}

开始将消息追加到当前文件夹的末尾。如果未指定当前文件夹，则使用默认文件夹。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::SharedPtr < IConnection > connection, System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| fileName | 将要上传的邮件的文件名 (*.eml) |

---

## BeginAppendMessage (3 of 16) {#beginappendmessage_3}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 将接收邮件的文件夹 |
| 消息 | 要上传的邮件 |

---

## BeginAppendMessage (4 of 16) {#beginappendmessage_4}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < MailMessage > message, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 将接收邮件的文件夹 |
| 消息 | 要上传的邮件 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAppendMessage (5 of 16) {#beginappendmessage_5}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < MailMessage > message, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 将接收邮件的文件夹 |
| 消息 | 要上传的邮件 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginAppendMessage (6 of 16) {#beginappendmessage_6}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::SharedPtr < IConnection > connection, System::String folderName, System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 将接收邮件的文件夹 |
| fileName | 将要上传的邮件的文件名 (*.eml) |

---

## BeginAppendMessage (7 of 16) {#beginappendmessage_7}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::SharedPtr < IConnection > connection, System::String folderName, System::String fileName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 将接收邮件的文件夹 |
| fileName | 将要上传的邮件的文件名 (*.eml) |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAppendMessage (8 of 16) {#beginappendmessage_8}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::SharedPtr < IConnection > connection, System::String folderName, System::String fileName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 将接收邮件的文件夹 |
| fileName | 将要上传的邮件的文件名 (*.eml) |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginAppendMessage (9 of 16) {#beginappendmessage_9}

开始将消息追加到指定文件夹的末尾；如果未指定当前文件夹，则使用默认文件夹。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 要上传的邮件 |

---

## BeginAppendMessage (10 of 16) {#beginappendmessage_10}

开始将消息追加到当前文件夹的末尾。如果未指定当前文件夹，则使用默认文件夹。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| fileName | 将要上传的邮件的文件名 (*.eml) |

---

## BeginAppendMessage (11 of 16) {#beginappendmessage_11}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::String folderName, System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 将接收邮件的文件夹 |
| 消息 | 要上传的邮件 |

---

## BeginAppendMessage (12 of 16) {#beginappendmessage_12}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::String folderName, System::SharedPtr < MailMessage > message, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 将接收邮件的文件夹 |
| 消息 | 要上传的邮件 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAppendMessage (13 of 16) {#beginappendmessage_13}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::String folderName, System::SharedPtr < MailMessage > message, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 将接收邮件的文件夹 |
| 消息 | 要上传的邮件 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginAppendMessage (14 of 16) {#beginappendmessage_14}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::String folderName, System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 将接收邮件的文件夹 |
| fileName | 将要上传的邮件的文件名 (*.eml) |

---

## BeginAppendMessage (15 of 16) {#beginappendmessage_15}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::String folderName, System::String fileName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 将接收邮件的文件夹 |
| fileName | 将要上传的邮件的文件名 (*.eml) |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAppendMessage (16 of 16) {#beginappendmessage_16}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::String folderName, System::String fileName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 将接收邮件的文件夹 |
| fileName | 将要上传的邮件的文件名 (*.eml) |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

