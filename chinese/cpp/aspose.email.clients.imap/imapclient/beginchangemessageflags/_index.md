---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginChangeMessageFlags 方法"
linktitle: "BeginChangeMessageFlags"
articleTitle: "BeginChangeMessageFlags"
second_title: "Aspose.Email for C++"
description: "更改消息的标志"
type: docs
weight: 90
url: /zh/cpp/aspose.email.clients.imap/imapclient/beginchangemessageflags/
---

## BeginChangeMessageFlags (1 of 84) {#beginchangemessageflags_1}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 标志值 |

---

## BeginChangeMessageFlags (2 of 84) {#beginchangemessageflags_2}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (3 of 84) {#beginchangemessageflags_3}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (4 of 84) {#beginchangemessageflags_4}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginChangeMessageFlags (5 of 84) {#beginchangemessageflags_5}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (6 of 84) {#beginchangemessageflags_6}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginChangeMessageFlags (7 of 84) {#beginchangemessageflags_7}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |

---

## BeginChangeMessageFlags (8 of 84) {#beginchangemessageflags_8}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (9 of 84) {#beginchangemessageflags_9}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (10 of 84) {#beginchangemessageflags_10}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginChangeMessageFlags (11 of 84) {#beginchangemessageflags_11}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (12 of 84) {#beginchangemessageflags_12}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginChangeMessageFlags (13 of 84) {#beginchangemessageflags_13}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 标志 | 标志值 |

---

## BeginChangeMessageFlags (14 of 84) {#beginchangemessageflags_14}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (15 of 84) {#beginchangemessageflags_15}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (16 of 84) {#beginchangemessageflags_16}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginChangeMessageFlags (17 of 84) {#beginchangemessageflags_17}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (18 of 84) {#beginchangemessageflags_18}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginChangeMessageFlags (19 of 84) {#beginchangemessageflags_19}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |

---

## BeginChangeMessageFlags (20 of 84) {#beginchangemessageflags_20}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (21 of 84) {#beginchangemessageflags_21}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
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

## BeginChangeMessageFlags (22 of 84) {#beginchangemessageflags_22}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginChangeMessageFlags (23 of 84) {#beginchangemessageflags_23}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (24 of 84) {#beginchangemessageflags_24}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginChangeMessageFlags (25 of 84) {#beginchangemessageflags_25}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |

---

## BeginChangeMessageFlags (26 of 84) {#beginchangemessageflags_26}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (27 of 84) {#beginchangemessageflags_27}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (28 of 84) {#beginchangemessageflags_28}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginChangeMessageFlags (29 of 84) {#beginchangemessageflags_29}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (30 of 84) {#beginchangemessageflags_30}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginChangeMessageFlags (31 of 84) {#beginchangemessageflags_31}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |

---

## BeginChangeMessageFlags (32 of 84) {#beginchangemessageflags_32}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (33 of 84) {#beginchangemessageflags_33}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (34 of 84) {#beginchangemessageflags_34}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginChangeMessageFlags (35 of 84) {#beginchangemessageflags_35}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (36 of 84) {#beginchangemessageflags_36}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginChangeMessageFlags (37 of 84) {#beginchangemessageflags_37}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |

---

## BeginChangeMessageFlags (38 of 84) {#beginchangemessageflags_38}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (39 of 84) {#beginchangemessageflags_39}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (40 of 84) {#beginchangemessageflags_40}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginChangeMessageFlags (41 of 84) {#beginchangemessageflags_41}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (42 of 84) {#beginchangemessageflags_42}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginChangeMessageFlags (43 of 84) {#beginchangemessageflags_43}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |

---

## BeginChangeMessageFlags (44 of 84) {#beginchangemessageflags_44}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (45 of 84) {#beginchangemessageflags_45}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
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

## BeginChangeMessageFlags (46 of 84) {#beginchangemessageflags_46}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginChangeMessageFlags (47 of 84) {#beginchangemessageflags_47}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (48 of 84) {#beginchangemessageflags_48}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginChangeMessageFlags (49 of 84) {#beginchangemessageflags_49}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |
| 标志 | 标志值 |

---

## BeginChangeMessageFlags (50 of 84) {#beginchangemessageflags_50}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (51 of 84) {#beginchangemessageflags_51}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (52 of 84) {#beginchangemessageflags_52}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginChangeMessageFlags (53 of 84) {#beginchangemessageflags_53}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (54 of 84) {#beginchangemessageflags_54}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginChangeMessageFlags (55 of 84) {#beginchangemessageflags_55}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |

---

## BeginChangeMessageFlags (56 of 84) {#beginchangemessageflags_56}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (57 of 84) {#beginchangemessageflags_57}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (58 of 84) {#beginchangemessageflags_58}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginChangeMessageFlags (59 of 84) {#beginchangemessageflags_59}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (60 of 84) {#beginchangemessageflags_60}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginChangeMessageFlags (61 of 84) {#beginchangemessageflags_61}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |

---

## BeginChangeMessageFlags (62 of 84) {#beginchangemessageflags_62}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (63 of 84) {#beginchangemessageflags_63}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (64 of 84) {#beginchangemessageflags_64}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginChangeMessageFlags (65 of 84) {#beginchangemessageflags_65}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (66 of 84) {#beginchangemessageflags_66}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginChangeMessageFlags (67 of 84) {#beginchangemessageflags_67}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |

---

## BeginChangeMessageFlags (68 of 84) {#beginchangemessageflags_68}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (69 of 84) {#beginchangemessageflags_69}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (70 of 84) {#beginchangemessageflags_70}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginChangeMessageFlags (71 of 84) {#beginchangemessageflags_71}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (72 of 84) {#beginchangemessageflags_72}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginChangeMessageFlags (73 of 84) {#beginchangemessageflags_73}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |

---

## BeginChangeMessageFlags (74 of 84) {#beginchangemessageflags_74}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (75 of 84) {#beginchangemessageflags_75}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (76 of 84) {#beginchangemessageflags_76}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginChangeMessageFlags (77 of 84) {#beginchangemessageflags_77}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (78 of 84) {#beginchangemessageflags_78}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginChangeMessageFlags (79 of 84) {#beginchangemessageflags_79}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |
| 标志 | 标志值 |

---

## BeginChangeMessageFlags (80 of 84) {#beginchangemessageflags_80}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (81 of 84) {#beginchangemessageflags_81}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (82 of 84) {#beginchangemessageflags_82}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |
| 标志 | 标志值 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginChangeMessageFlags (83 of 84) {#beginchangemessageflags_83}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginChangeMessageFlags (84 of 84) {#beginchangemessageflags_84}

更改消息的标志

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |
| 标志 | 标志值 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

