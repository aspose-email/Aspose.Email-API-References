---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginRemoveMessageFlags 方法"
linktitle: "BeginRemoveMessageFlags"
articleTitle: "BeginRemoveMessageFlags"
second_title: "Aspose.Email for C++"
description: "异步移除消息的标志"
type: docs
weight: 390
url: /zh/cpp/aspose.email.clients.imap/imapclient/beginremovemessageflags/
---

## BeginRemoveMessageFlags (1 of 84) {#beginremovemessageflags_1}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |

---

## BeginRemoveMessageFlags (2 of 84) {#beginremovemessageflags_2}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (3 of 84) {#beginremovemessageflags_3}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (4 of 84) {#beginremovemessageflags_4}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (5 of 84) {#beginremovemessageflags_5}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (6 of 84) {#beginremovemessageflags_6}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (7 of 84) {#beginremovemessageflags_7}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |

---

## BeginRemoveMessageFlags (8 of 84) {#beginremovemessageflags_8}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (9 of 84) {#beginremovemessageflags_9}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (10 of 84) {#beginremovemessageflags_10}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (11 of 84) {#beginremovemessageflags_11}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (12 of 84) {#beginremovemessageflags_12}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (13 of 84) {#beginremovemessageflags_13}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |

---

## BeginRemoveMessageFlags (14 of 84) {#beginremovemessageflags_14}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (15 of 84) {#beginremovemessageflags_15}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (16 of 84) {#beginremovemessageflags_16}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (17 of 84) {#beginremovemessageflags_17}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (18 of 84) {#beginremovemessageflags_18}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (19 of 84) {#beginremovemessageflags_19}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |

---

## BeginRemoveMessageFlags (20 of 84) {#beginremovemessageflags_20}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (21 of 84) {#beginremovemessageflags_21}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (22 of 84) {#beginremovemessageflags_22}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (23 of 84) {#beginremovemessageflags_23}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (24 of 84) {#beginremovemessageflags_24}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (25 of 84) {#beginremovemessageflags_25}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |

---

## BeginRemoveMessageFlags (26 of 84) {#beginremovemessageflags_26}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (27 of 84) {#beginremovemessageflags_27}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (28 of 84) {#beginremovemessageflags_28}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (29 of 84) {#beginremovemessageflags_29}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (30 of 84) {#beginremovemessageflags_30}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (31 of 84) {#beginremovemessageflags_31}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |

---

## BeginRemoveMessageFlags (32 of 84) {#beginremovemessageflags_32}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (33 of 84) {#beginremovemessageflags_33}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (34 of 84) {#beginremovemessageflags_34}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (35 of 84) {#beginremovemessageflags_35}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (36 of 84) {#beginremovemessageflags_36}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (37 of 84) {#beginremovemessageflags_37}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |

---

## BeginRemoveMessageFlags (38 of 84) {#beginremovemessageflags_38}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (39 of 84) {#beginremovemessageflags_39}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (40 of 84) {#beginremovemessageflags_40}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (41 of 84) {#beginremovemessageflags_41}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (42 of 84) {#beginremovemessageflags_42}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (43 of 84) {#beginremovemessageflags_43}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |

---

## BeginRemoveMessageFlags (44 of 84) {#beginremovemessageflags_44}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (45 of 84) {#beginremovemessageflags_45}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (46 of 84) {#beginremovemessageflags_46}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (47 of 84) {#beginremovemessageflags_47}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (48 of 84) {#beginremovemessageflags_48}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (49 of 84) {#beginremovemessageflags_49}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |

---

## BeginRemoveMessageFlags (50 of 84) {#beginremovemessageflags_50}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (51 of 84) {#beginremovemessageflags_51}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (52 of 84) {#beginremovemessageflags_52}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (53 of 84) {#beginremovemessageflags_53}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (54 of 84) {#beginremovemessageflags_54}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (55 of 84) {#beginremovemessageflags_55}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |

---

## BeginRemoveMessageFlags (56 of 84) {#beginremovemessageflags_56}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (57 of 84) {#beginremovemessageflags_57}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (58 of 84) {#beginremovemessageflags_58}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (59 of 84) {#beginremovemessageflags_59}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (60 of 84) {#beginremovemessageflags_60}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (61 of 84) {#beginremovemessageflags_61}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |

---

## BeginRemoveMessageFlags (62 of 84) {#beginremovemessageflags_62}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (63 of 84) {#beginremovemessageflags_63}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (64 of 84) {#beginremovemessageflags_64}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (65 of 84) {#beginremovemessageflags_65}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (66 of 84) {#beginremovemessageflags_66}

移除该消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (67 of 84) {#beginremovemessageflags_67}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |

---

## BeginRemoveMessageFlags (68 of 84) {#beginremovemessageflags_68}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (69 of 84) {#beginremovemessageflags_69}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (70 of 84) {#beginremovemessageflags_70}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (71 of 84) {#beginremovemessageflags_71}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (72 of 84) {#beginremovemessageflags_72}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (73 of 84) {#beginremovemessageflags_73}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |

---

## BeginRemoveMessageFlags (74 of 84) {#beginremovemessageflags_74}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (75 of 84) {#beginremovemessageflags_75}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (76 of 84) {#beginremovemessageflags_76}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (77 of 84) {#beginremovemessageflags_77}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (78 of 84) {#beginremovemessageflags_78}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (79 of 84) {#beginremovemessageflags_79}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |

---

## BeginRemoveMessageFlags (80 of 84) {#beginremovemessageflags_80}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (81 of 84) {#beginremovemessageflags_81}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (82 of 84) {#beginremovemessageflags_82}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginRemoveMessageFlags (83 of 84) {#beginremovemessageflags_83}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginRemoveMessageFlags (84 of 84) {#beginremovemessageflags_84}

异步移除消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

