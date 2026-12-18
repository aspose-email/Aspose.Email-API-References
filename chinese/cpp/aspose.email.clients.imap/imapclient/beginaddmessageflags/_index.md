---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginAddMessageFlags 方法"
linktitle: "BeginAddMessageFlags"
articleTitle: "BeginAddMessageFlags"
second_title: "Aspose.Email for C++"
description: "异步向消息添加标志"
type: docs
weight: 50
url: /zh/cpp/aspose.email.clients.imap/imapclient/beginaddmessageflags/
---

## BeginAddMessageFlags (1 of 84) {#beginaddmessageflags_1}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |

---

## BeginAddMessageFlags (2 of 84) {#beginaddmessageflags_2}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (3 of 84) {#beginaddmessageflags_3}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (4 of 84) {#beginaddmessageflags_4}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginAddMessageFlags (5 of 84) {#beginaddmessageflags_5}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (6 of 84) {#beginaddmessageflags_6}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginAddMessageFlags (7 of 84) {#beginaddmessageflags_7}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |

---

## BeginAddMessageFlags (8 of 84) {#beginaddmessageflags_8}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (9 of 84) {#beginaddmessageflags_9}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (10 of 84) {#beginaddmessageflags_10}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginAddMessageFlags (11 of 84) {#beginaddmessageflags_11}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (12 of 84) {#beginaddmessageflags_12}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginAddMessageFlags (13 of 84) {#beginaddmessageflags_13}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |

---

## BeginAddMessageFlags (14 of 84) {#beginaddmessageflags_14}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (15 of 84) {#beginaddmessageflags_15}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (16 of 84) {#beginaddmessageflags_16}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginAddMessageFlags (17 of 84) {#beginaddmessageflags_17}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (18 of 84) {#beginaddmessageflags_18}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginAddMessageFlags (19 of 84) {#beginaddmessageflags_19}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |

---

## BeginAddMessageFlags (20 of 84) {#beginaddmessageflags_20}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (21 of 84) {#beginaddmessageflags_21}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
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

## BeginAddMessageFlags (22 of 84) {#beginaddmessageflags_22}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginAddMessageFlags (23 of 84) {#beginaddmessageflags_23}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (24 of 84) {#beginaddmessageflags_24}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginAddMessageFlags (25 of 84) {#beginaddmessageflags_25}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |

---

## BeginAddMessageFlags (26 of 84) {#beginaddmessageflags_26}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (27 of 84) {#beginaddmessageflags_27}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (28 of 84) {#beginaddmessageflags_28}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginAddMessageFlags (29 of 84) {#beginaddmessageflags_29}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (30 of 84) {#beginaddmessageflags_30}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginAddMessageFlags (31 of 84) {#beginaddmessageflags_31}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |

---

## BeginAddMessageFlags (32 of 84) {#beginaddmessageflags_32}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (33 of 84) {#beginaddmessageflags_33}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (34 of 84) {#beginaddmessageflags_34}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginAddMessageFlags (35 of 84) {#beginaddmessageflags_35}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (36 of 84) {#beginaddmessageflags_36}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginAddMessageFlags (37 of 84) {#beginaddmessageflags_37}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |

---

## BeginAddMessageFlags (38 of 84) {#beginaddmessageflags_38}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (39 of 84) {#beginaddmessageflags_39}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (40 of 84) {#beginaddmessageflags_40}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginAddMessageFlags (41 of 84) {#beginaddmessageflags_41}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (42 of 84) {#beginaddmessageflags_42}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginAddMessageFlags (43 of 84) {#beginaddmessageflags_43}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |

---

## BeginAddMessageFlags (44 of 84) {#beginaddmessageflags_44}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (45 of 84) {#beginaddmessageflags_45}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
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

## BeginAddMessageFlags (46 of 84) {#beginaddmessageflags_46}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginAddMessageFlags (47 of 84) {#beginaddmessageflags_47}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (48 of 84) {#beginaddmessageflags_48}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginAddMessageFlags (49 of 84) {#beginaddmessageflags_49}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |

---

## BeginAddMessageFlags (50 of 84) {#beginaddmessageflags_50}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (51 of 84) {#beginaddmessageflags_51}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (52 of 84) {#beginaddmessageflags_52}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginAddMessageFlags (53 of 84) {#beginaddmessageflags_53}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (54 of 84) {#beginaddmessageflags_54}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginAddMessageFlags (55 of 84) {#beginaddmessageflags_55}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |

---

## BeginAddMessageFlags (56 of 84) {#beginaddmessageflags_56}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (57 of 84) {#beginaddmessageflags_57}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (58 of 84) {#beginaddmessageflags_58}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginAddMessageFlags (59 of 84) {#beginaddmessageflags_59}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (60 of 84) {#beginaddmessageflags_60}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginAddMessageFlags (61 of 84) {#beginaddmessageflags_61}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |

---

## BeginAddMessageFlags (62 of 84) {#beginaddmessageflags_62}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (63 of 84) {#beginaddmessageflags_63}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (64 of 84) {#beginaddmessageflags_64}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginAddMessageFlags (65 of 84) {#beginaddmessageflags_65}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (66 of 84) {#beginaddmessageflags_66}

添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginAddMessageFlags (67 of 84) {#beginaddmessageflags_67}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |

---

## BeginAddMessageFlags (68 of 84) {#beginaddmessageflags_68}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (69 of 84) {#beginaddmessageflags_69}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (70 of 84) {#beginaddmessageflags_70}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginAddMessageFlags (71 of 84) {#beginaddmessageflags_71}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (72 of 84) {#beginaddmessageflags_72}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginAddMessageFlags (73 of 84) {#beginaddmessageflags_73}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |

---

## BeginAddMessageFlags (74 of 84) {#beginaddmessageflags_74}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (75 of 84) {#beginaddmessageflags_75}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (76 of 84) {#beginaddmessageflags_76}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginAddMessageFlags (77 of 84) {#beginaddmessageflags_77}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (78 of 84) {#beginaddmessageflags_78}

异步添加消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginAddMessageFlags (79 of 84) {#beginaddmessageflags_79}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |

---

## BeginAddMessageFlags (80 of 84) {#beginaddmessageflags_80}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (81 of 84) {#beginaddmessageflags_81}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (82 of 84) {#beginaddmessageflags_82}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginAddMessageFlags (83 of 84) {#beginaddmessageflags_83}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginAddMessageFlags (84 of 84) {#beginaddmessageflags_84}

异步向消息添加标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

