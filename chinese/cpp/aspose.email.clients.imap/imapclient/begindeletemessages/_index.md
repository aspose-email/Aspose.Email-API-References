---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginDeleteMessages 方法"
linktitle: "BeginDeleteMessages"
articleTitle: "BeginDeleteMessages"
second_title: "Aspose.Email for C++"
description: "异步将具有指定序列号的消息标记为已删除"
type: docs
weight: 170
url: /zh/cpp/aspose.email.clients.imap/imapclient/begindeletemessages/
---

## BeginDeleteMessages (1 of 96) {#begindeletemessages_1}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(int32_t startSequence, int32_t endSequence)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |

---

## BeginDeleteMessages (2 of 96) {#begindeletemessages_2}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(int32_t startSequence, int32_t endSequence, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessages (3 of 96) {#begindeletemessages_3}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(int32_t startSequence, int32_t endSequence, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (4 of 96) {#begindeletemessages_4}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(int32_t startSequence, int32_t endSequence, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (5 of 96) {#begindeletemessages_5}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(int32_t startSequence, int32_t endSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (6 of 96) {#begindeletemessages_6}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(int32_t startSequence, int32_t endSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (7 of 96) {#begindeletemessages_7}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |

---

## BeginDeleteMessages (8 of 96) {#begindeletemessages_8}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessages (9 of 96) {#begindeletemessages_9}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (10 of 96) {#begindeletemessages_10}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (11 of 96) {#begindeletemessages_11}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (12 of 96) {#begindeletemessages_12}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (13 of 96) {#begindeletemessages_13}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |

---

## BeginDeleteMessages (14 of 96) {#begindeletemessages_14}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessages (15 of 96) {#begindeletemessages_15}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (16 of 96) {#begindeletemessages_16}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (17 of 96) {#begindeletemessages_17}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (18 of 96) {#begindeletemessages_18}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (19 of 96) {#begindeletemessages_19}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |

---

## BeginDeleteMessages (20 of 96) {#begindeletemessages_20}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (21 of 96) {#begindeletemessages_21}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, bool commitNow, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (22 of 96) {#begindeletemessages_22}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (23 of 96) {#begindeletemessages_23}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessages (24 of 96) {#begindeletemessages_24}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (25 of 96) {#begindeletemessages_25}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (26 of 96) {#begindeletemessages_26}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (27 of 96) {#begindeletemessages_27}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (28 of 96) {#begindeletemessages_28}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (29 of 96) {#begindeletemessages_29}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (30 of 96) {#begindeletemessages_30}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (31 of 96) {#begindeletemessages_31}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |

---

## BeginDeleteMessages (32 of 96) {#begindeletemessages_32}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (33 of 96) {#begindeletemessages_33}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, bool commitNow, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (34 of 96) {#begindeletemessages_34}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (35 of 96) {#begindeletemessages_35}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessages (36 of 96) {#begindeletemessages_36}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (37 of 96) {#begindeletemessages_37}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (38 of 96) {#begindeletemessages_38}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (39 of 96) {#begindeletemessages_39}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (40 of 96) {#begindeletemessages_40}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (41 of 96) {#begindeletemessages_41}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (42 of 96) {#begindeletemessages_42}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (43 of 96) {#begindeletemessages_43}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |

---

## BeginDeleteMessages (44 of 96) {#begindeletemessages_44}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (45 of 96) {#begindeletemessages_45}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, bool commitNow, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (46 of 96) {#begindeletemessages_46}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (47 of 96) {#begindeletemessages_47}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessages (48 of 96) {#begindeletemessages_48}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, int64_t modificationSequence, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (49 of 96) {#begindeletemessages_49}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (50 of 96) {#begindeletemessages_50}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (51 of 96) {#begindeletemessages_51}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (52 of 96) {#begindeletemessages_52}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (53 of 96) {#begindeletemessages_53}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (54 of 96) {#begindeletemessages_54}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (55 of 96) {#begindeletemessages_55}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |

---

## BeginDeleteMessages (56 of 96) {#begindeletemessages_56}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessages (57 of 96) {#begindeletemessages_57}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (58 of 96) {#begindeletemessages_58}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (59 of 96) {#begindeletemessages_59}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (60 of 96) {#begindeletemessages_60}

异步将具有指定序列号的消息标记为已删除

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (61 of 96) {#begindeletemessages_61}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |

---

## BeginDeleteMessages (62 of 96) {#begindeletemessages_62}

开始异步删除消息。仅当服务器支持 UIDPLUS 扩展时，此方法才有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (63 of 96) {#begindeletemessages_63}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, bool commitNow, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (64 of 96) {#begindeletemessages_64}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (65 of 96) {#begindeletemessages_65}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessages (66 of 96) {#begindeletemessages_66}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (67 of 96) {#begindeletemessages_67}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (68 of 96) {#begindeletemessages_68}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (69 of 96) {#begindeletemessages_69}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (70 of 96) {#begindeletemessages_70}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (71 of 96) {#begindeletemessages_71}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (72 of 96) {#begindeletemessages_72}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (73 of 96) {#begindeletemessages_73}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |

---

## BeginDeleteMessages (74 of 96) {#begindeletemessages_74}

开始异步删除消息。仅当服务器支持 UIDPLUS 扩展时，此方法才有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (75 of 96) {#begindeletemessages_75}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, bool commitNow, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (76 of 96) {#begindeletemessages_76}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (77 of 96) {#begindeletemessages_77}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessages (78 of 96) {#begindeletemessages_78}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (79 of 96) {#begindeletemessages_79}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (80 of 96) {#begindeletemessages_80}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (81 of 96) {#begindeletemessages_81}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (82 of 96) {#begindeletemessages_82}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (83 of 96) {#begindeletemessages_83}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (84 of 96) {#begindeletemessages_84}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (85 of 96) {#begindeletemessages_85}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |

---

## BeginDeleteMessages (86 of 96) {#begindeletemessages_86}

开始异步删除消息。仅当服务器支持 UIDPLUS 扩展时，此方法才有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (87 of 96) {#begindeletemessages_87}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid, bool commitNow, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (88 of 96) {#begindeletemessages_88}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (89 of 96) {#begindeletemessages_89}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessages (90 of 96) {#begindeletemessages_90}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid, int64_t modificationSequence, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (91 of 96) {#begindeletemessages_91}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (92 of 96) {#begindeletemessages_92}

开始异步删除消息。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (93 of 96) {#begindeletemessages_93}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (94 of 96) {#begindeletemessages_94}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginDeleteMessages (95 of 96) {#begindeletemessages_95}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginDeleteMessages (96 of 96) {#begindeletemessages_96}

开始异步消息删除。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

