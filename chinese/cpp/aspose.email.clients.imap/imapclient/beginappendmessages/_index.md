---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginAppendMessages 方法"
linktitle: "BeginAppendMessages"
articleTitle: "BeginAppendMessages"
second_title: "Aspose.Email for C++"
description: "开始将消息追加到指定文件夹的末尾；如果未指定当前文件夹，则使用默认文件夹。"
type: docs
weight: 70
url: /zh/cpp/aspose.email.clients.imap/imapclient/beginappendmessages/
---

## BeginAppendMessages (1 of 16) {#beginappendmessages_1}

开始将消息追加到指定文件夹的末尾；如果未指定当前文件夹，则使用默认文件夹。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 消息 | 待上传的电子邮件消息的枚举 |

---

## BeginAppendMessages (2 of 16) {#beginappendmessages_2}

开始将消息追加到当前文件夹的末尾。如果未指定当前文件夹，则使用默认文件夹。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> fileNames)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| fileNames | 将要上传的电子邮件消息的文件名 (*.eml) |

---

## BeginAppendMessages (3 of 16) {#beginappendmessages_3}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 将接收邮件的文件夹 |
| 消息 | 待上传的电子邮件消息的枚举 |

---

## BeginAppendMessages (4 of 16) {#beginappendmessages_4}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 将接收邮件的文件夹 |
| 消息 | 待上传的电子邮件消息的枚举 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAppendMessages (5 of 16) {#beginappendmessages_5}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 将接收邮件的文件夹 |
| 消息 | 待上传的电子邮件消息的枚举 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginAppendMessages (6 of 16) {#beginappendmessages_6}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> fileNames)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 将接收邮件的文件夹 |
| fileNames | 将要上传的电子邮件消息的文件名 (*.eml) |

---

## BeginAppendMessages (7 of 16) {#beginappendmessages_7}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> fileNames, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 将接收邮件的文件夹 |
| fileNames | 将要上传的电子邮件消息的文件名 (*.eml) |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAppendMessages (8 of 16) {#beginappendmessages_8}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> fileNames, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 将接收邮件的文件夹 |
| fileNames | 将要上传的电子邮件消息的文件名 (*.eml) |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginAppendMessages (9 of 16) {#beginappendmessages_9}

开始将消息追加到指定文件夹的末尾；如果未指定当前文件夹，则使用默认文件夹。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 待上传的电子邮件消息的枚举 |

---

## BeginAppendMessages (10 of 16) {#beginappendmessages_10}

开始将消息追加到当前文件夹的末尾。如果未指定当前文件夹，则使用默认文件夹。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> fileNames)
```

| 参数 | 描述 |
| --- | --- |
| fileNames | 将要上传的电子邮件消息的文件名 (*.eml) |

---

## BeginAppendMessages (11 of 16) {#beginappendmessages_11}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 将接收邮件的文件夹 |
| 消息 | 待上传的电子邮件消息的枚举 |

---

## BeginAppendMessages (12 of 16) {#beginappendmessages_12}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 将接收邮件的文件夹 |
| 消息 | 待上传的电子邮件消息的枚举 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAppendMessages (13 of 16) {#beginappendmessages_13}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 将接收邮件的文件夹 |
| 消息 | 待上传的电子邮件消息的枚举 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginAppendMessages (14 of 16) {#beginappendmessages_14}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> fileNames)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 将接收邮件的文件夹 |
| fileNames | 将要上传的电子邮件消息的文件名 (*.eml) |

---

## BeginAppendMessages (15 of 16) {#beginappendmessages_15}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> fileNames, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 将接收邮件的文件夹 |
| fileNames | 将要上传的电子邮件消息的文件名 (*.eml) |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAppendMessages (16 of 16) {#beginappendmessages_16}

开始将消息追加到指定文件夹的末尾

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> fileNames, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 将接收邮件的文件夹 |
| fileNames | 将要上传的电子邮件消息的文件名 (*.eml) |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

