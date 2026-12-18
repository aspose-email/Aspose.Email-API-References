---
title: "Aspose::Email::Clients::Pop3::Pop3Client::BeginGetMailboxInfo 方法"
linktitle: "BeginGetMailboxInfo"
articleTitle: "BeginGetMailboxInfo"
second_title: "Aspose.Email for C++"
description: "开始获取邮箱状态信息"
type: docs
weight: 60
url: /zh/cpp/aspose.email.clients.pop3/pop3client/begingetmailboxinfo/
---

## BeginGetMailboxInfo (1 of 7) {#begingetmailboxinfo_1}

开始获取邮箱状态信息

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginGetMailboxInfo()
```

---

## BeginGetMailboxInfo (2 of 7) {#begingetmailboxinfo_2}

开始获取邮箱状态信息

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginGetMailboxInfo(System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginGetMailboxInfo (3 of 7) {#begingetmailboxinfo_3}

开始获取邮箱状态信息

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginGetMailboxInfo(System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginGetMailboxInfo (4 of 7) {#begingetmailboxinfo_4}

开始获取邮箱状态信息

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginGetMailboxInfo(System::SharedPtr < IConnection > connection)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |

---

## BeginGetMailboxInfo (5 of 7) {#begingetmailboxinfo_5}

开始获取邮箱状态信息

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginGetMailboxInfo(System::SharedPtr < IConnection > connection, bool closeTransaction, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| closeTransaction | 指示在检索列表之前是否必须关闭当前事务。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginGetMailboxInfo (6 of 7) {#begingetmailboxinfo_6}

开始获取邮箱状态信息

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginGetMailboxInfo(System::SharedPtr < IConnection > connection, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginGetMailboxInfo (7 of 7) {#begingetmailboxinfo_7}

开始获取邮箱状态信息

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginGetMailboxInfo(System::SharedPtr < IConnection > connection, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

