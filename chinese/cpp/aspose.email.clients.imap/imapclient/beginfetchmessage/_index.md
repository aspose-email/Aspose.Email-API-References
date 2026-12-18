---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginFetchMessage 方法"
linktitle: "BeginFetchMessage"
articleTitle: "BeginFetchMessage"
second_title: "Aspose.Email for C++"
description: "开始异步获取消息。"
type: docs
weight: 200
url: /zh/cpp/aspose.email.clients.imap/imapclient/beginfetchmessage/
---

## BeginFetchMessage (1 of 18) {#beginfetchmessage_1}

开始异步获取消息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(int32_t sequenceNumber)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |

---

## BeginFetchMessage (2 of 18) {#beginfetchmessage_2}

开始异步获取消息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(int32_t sequenceNumber, bool ignoreAttachment)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| ignoreAttachment | 一个值，用于定义是否不加载附件。如果设置为 true，则仅获取消息头、消息正文和附件信息。附件内容不被加载 |

---

## BeginFetchMessage (3 of 18) {#beginfetchmessage_3}

开始异步获取消息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(int32_t sequenceNumber, bool ignoreAttachment, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| ignoreAttachment | 一个值，用于定义是否不加载附件。如果设置为 true，则仅获取消息头、消息正文和附件信息。附件内容不被加载 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginFetchMessage (4 of 18) {#beginfetchmessage_4}

开始异步获取消息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(int32_t sequenceNumber, bool ignoreAttachment, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| ignoreAttachment | 一个值，用于定义是否不加载附件。如果设置为 true，则仅获取消息头、消息正文和附件信息。附件内容不被加载 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginFetchMessage (5 of 18) {#beginfetchmessage_5}

开始异步获取消息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(int32_t sequenceNumber, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginFetchMessage (6 of 18) {#beginfetchmessage_6}

开始异步获取消息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(int32_t sequenceNumber, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginFetchMessage (7 of 18) {#beginfetchmessage_7}

开始异步获取消息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |

---

## BeginFetchMessage (8 of 18) {#beginfetchmessage_8}

开始异步获取消息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, bool ignoreAttachment)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| ignoreAttachment | 一个值，用于定义是否不加载附件。如果设置为 true，则仅获取消息头、消息正文和附件信息。附件内容不被加载 |

---

## BeginFetchMessage (9 of 18) {#beginfetchmessage_9}

开始异步获取消息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, bool ignoreAttachment, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| ignoreAttachment | 一个值，用于定义是否不加载附件。如果设置为 true，则仅获取消息头、消息正文和附件信息。附件内容不被加载 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginFetchMessage (10 of 18) {#beginfetchmessage_10}

开始异步获取消息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, bool ignoreAttachment, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| ignoreAttachment | 一个值，用于定义是否不加载附件。如果设置为 true，则仅获取消息头、消息正文和附件信息。附件内容不被加载 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginFetchMessage (11 of 18) {#beginfetchmessage_11}

开始异步获取消息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginFetchMessage (12 of 18) {#beginfetchmessage_12}

开始异步获取消息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginFetchMessage (13 of 18) {#beginfetchmessage_13}

开始异步获取消息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::SharedPtr < IConnection > connection, System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识 |

---

## BeginFetchMessage (14 of 18) {#beginfetchmessage_14}

开始异步获取消息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginFetchMessage (15 of 18) {#beginfetchmessage_15}

开始异步获取消息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginFetchMessage (16 of 18) {#beginfetchmessage_16}

开始异步获取消息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识 |

---

## BeginFetchMessage (17 of 18) {#beginfetchmessage_17}

开始异步获取消息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::String uniqueId, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginFetchMessage (18 of 18) {#beginfetchmessage_18}

开始异步获取消息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::String uniqueId, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

