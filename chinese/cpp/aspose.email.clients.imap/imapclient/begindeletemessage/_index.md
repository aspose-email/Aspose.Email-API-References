---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginDeleteMessage 方法"
linktitle: "BeginDeleteMessage"
articleTitle: "BeginDeleteMessage"
second_title: "Aspose.Email for C++"
description: "异步将具有指定序列号的消息标记为已删除"
type: docs
weight: 160
url: /zh/cpp/aspose.email.clients.imap/imapclient/begindeletemessage/
---

## BeginDeleteMessage (1 of 36) {#begindeletemessage_1}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(int32_t sequenceNumber)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |

---

## BeginDeleteMessage (2 of 36) {#begindeletemessage_2}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(int32_t sequenceNumber, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessage (3 of 36) {#begindeletemessage_3}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(int32_t sequenceNumber, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessage (4 of 36) {#begindeletemessage_4}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(int32_t sequenceNumber, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessage (5 of 36) {#begindeletemessage_5}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(int32_t sequenceNumber, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessage (6 of 36) {#begindeletemessage_6}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(int32_t sequenceNumber, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessage (7 of 36) {#begindeletemessage_7}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |

---

## BeginDeleteMessage (8 of 36) {#begindeletemessage_8}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessage (9 of 36) {#begindeletemessage_9}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessage (10 of 36) {#begindeletemessage_10}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessage (11 of 36) {#begindeletemessage_11}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessage (12 of 36) {#begindeletemessage_12}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessage (13 of 36) {#begindeletemessage_13}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |

---

## BeginDeleteMessage (14 of 36) {#begindeletemessage_14}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessage (15 of 36) {#begindeletemessage_15}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, bool commitNow, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessage (16 of 36) {#begindeletemessage_16}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessage (17 of 36) {#begindeletemessage_17}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessage (18 of 36) {#begindeletemessage_18}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, int64_t modificationSequence, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessage (19 of 36) {#begindeletemessage_19}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessage (20 of 36) {#begindeletemessage_20}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessage (21 of 36) {#begindeletemessage_21}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessage (22 of 36) {#begindeletemessage_22}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessage (23 of 36) {#begindeletemessage_23}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessage (24 of 36) {#begindeletemessage_24}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessage (25 of 36) {#begindeletemessage_25}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |

---

## BeginDeleteMessage (26 of 36) {#begindeletemessage_26}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessage (27 of 36) {#begindeletemessage_27}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId, bool commitNow, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessage (28 of 36) {#begindeletemessage_28}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessage (29 of 36) {#begindeletemessage_29}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessage (30 of 36) {#begindeletemessage_30}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId, int64_t modificationSequence, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessage (31 of 36) {#begindeletemessage_31}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessage (32 of 36) {#begindeletemessage_32}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessage (33 of 36) {#begindeletemessage_33}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessage (34 of 36) {#begindeletemessage_34}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessage (35 of 36) {#begindeletemessage_35}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessage (36 of 36) {#begindeletemessage_36}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

