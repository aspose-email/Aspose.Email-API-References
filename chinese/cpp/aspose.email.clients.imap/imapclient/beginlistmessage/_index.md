---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginListMessage 方法"
linktitle: "BeginListMessage"
articleTitle: "BeginListMessage"
second_title: "Aspose.Email for C++"
description: "开始获取关于消息的信息。"
type: docs
weight: 300
url: /zh/cpp/aspose.email.clients.imap/imapclient/beginlistmessage/
---

## BeginListMessage (1 of 24) {#beginlistmessage_1}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(int32_t sequenceNumber)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |

---

## BeginListMessage (2 of 24) {#beginlistmessage_2}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(int32_t sequenceNumber, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessage (3 of 24) {#beginlistmessage_3}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(int32_t sequenceNumber, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessage (4 of 24) {#beginlistmessage_4}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(int32_t sequenceNumber, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| messageExtraFields | 将要请求的消息的额外参数列表。 |

---

## BeginListMessage (5 of 24) {#beginlistmessage_5}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(int32_t sequenceNumber, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| messageExtraFields | 将要请求的消息的额外参数列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessage (6 of 24) {#beginlistmessage_6}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(int32_t sequenceNumber, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| messageExtraFields | 将要请求的消息的额外参数列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessage (7 of 24) {#beginlistmessage_7}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |

---

## BeginListMessage (8 of 24) {#beginlistmessage_8}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessage (9 of 24) {#beginlistmessage_9}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessage (10 of 24) {#beginlistmessage_10}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| messageExtraFields | 将要请求的消息的额外参数列表。 |

---

## BeginListMessage (11 of 24) {#beginlistmessage_11}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| messageExtraFields | 将要请求的消息的额外参数列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessage (12 of 24) {#beginlistmessage_12}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| messageExtraFields | 将要请求的消息的额外参数列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessage (13 of 24) {#beginlistmessage_13}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |

---

## BeginListMessage (14 of 24) {#beginlistmessage_14}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessage (15 of 24) {#beginlistmessage_15}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessage (16 of 24) {#beginlistmessage_16}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| messageExtraFields | 将要请求的消息的额外参数列表。 |

---

## BeginListMessage (17 of 24) {#beginlistmessage_17}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| messageExtraFields | 将要请求的消息的额外参数列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessage (18 of 24) {#beginlistmessage_18}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| messageExtraFields | 将要请求的消息的额外参数列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessage (19 of 24) {#beginlistmessage_19}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |

---

## BeginListMessage (20 of 24) {#beginlistmessage_20}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::String uniqueId, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessage (21 of 24) {#beginlistmessage_21}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::String uniqueId, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessage (22 of 24) {#beginlistmessage_22}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::String uniqueId, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| messageExtraFields | 将要请求的消息的额外参数列表。 |

---

## BeginListMessage (23 of 24) {#beginlistmessage_23}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::String uniqueId, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| messageExtraFields | 将要请求的消息的额外参数列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessage (24 of 24) {#beginlistmessage_24}

开始获取关于消息的信息。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::String uniqueId, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| messageExtraFields | 将要请求的消息的额外参数列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

