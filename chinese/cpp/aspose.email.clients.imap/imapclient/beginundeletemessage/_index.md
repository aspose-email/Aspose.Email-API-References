---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginUndeleteMessage 方法"
linktitle: "BeginUndeleteMessage"
articleTitle: "BeginUndeleteMessage"
second_title: "Aspose.Email for C++"
description: "将具有指定序列号的消息标记为未删除。"
type: docs
weight: 480
url: /zh/cpp/aspose.email.clients.imap/imapclient/beginundeletemessage/
---

## BeginUndeleteMessage (1 of 24) {#beginundeletemessage_1}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(int32_t sequenceNumber)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |

---

## BeginUndeleteMessage (2 of 24) {#beginundeletemessage_2}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(int32_t sequenceNumber, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginUndeleteMessage (3 of 24) {#beginundeletemessage_3}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(int32_t sequenceNumber, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginUndeleteMessage (4 of 24) {#beginundeletemessage_4}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(int32_t sequenceNumber, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginUndeleteMessage (5 of 24) {#beginundeletemessage_5}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(int32_t sequenceNumber, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginUndeleteMessage (6 of 24) {#beginundeletemessage_6}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(int32_t sequenceNumber, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginUndeleteMessage (7 of 24) {#beginundeletemessage_7}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |

---

## BeginUndeleteMessage (8 of 24) {#beginundeletemessage_8}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginUndeleteMessage (9 of 24) {#beginundeletemessage_9}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginUndeleteMessage (10 of 24) {#beginundeletemessage_10}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginUndeleteMessage (11 of 24) {#beginundeletemessage_11}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginUndeleteMessage (12 of 24) {#beginundeletemessage_12}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginUndeleteMessage (13 of 24) {#beginundeletemessage_13}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |

---

## BeginUndeleteMessage (14 of 24) {#beginundeletemessage_14}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginUndeleteMessage (15 of 24) {#beginundeletemessage_15}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginUndeleteMessage (16 of 24) {#beginundeletemessage_16}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginUndeleteMessage (17 of 24) {#beginundeletemessage_17}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginUndeleteMessage (18 of 24) {#beginundeletemessage_18}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginUndeleteMessage (19 of 24) {#beginundeletemessage_19}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |

---

## BeginUndeleteMessage (20 of 24) {#beginundeletemessage_20}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(System::String uniqueId, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginUndeleteMessage (21 of 24) {#beginundeletemessage_21}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(System::String uniqueId, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginUndeleteMessage (22 of 24) {#beginundeletemessage_22}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(System::String uniqueId, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginUndeleteMessage (23 of 24) {#beginundeletemessage_23}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(System::String uniqueId, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginUndeleteMessage (24 of 24) {#beginundeletemessage_24}

将具有指定序列号的消息标记为未删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUndeleteMessage(System::String uniqueId, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

