---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginCommitDeletes 方法"
linktitle: "BeginCommitDeletes"
articleTitle: "BeginCommitDeletes"
second_title: "Aspose.Email for C++"
description: "开始提交删除操作"
type: docs
weight: 110
url: /zh/cpp/aspose.email.clients.imap/imapclient/begincommitdeletes/
---

## BeginCommitDeletes (1 of 28) {#begincommitdeletes_1}

开始提交删除操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes()
```

---

## BeginCommitDeletes (2 of 28) {#begincommitdeletes_2}

开始提交删除操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(int32_t sleep)
```

| 参数 | 描述 |
| --- | --- |
| 睡眠 | 等待时间以毫秒完成操作 |

---

## BeginCommitDeletes (3 of 28) {#begincommitdeletes_3}

开始提交删除操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(int32_t sleep, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 睡眠 | 等待时间以毫秒完成操作 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginCommitDeletes (4 of 28) {#begincommitdeletes_4}

开始提交删除操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginCommitDeletes (5 of 28) {#begincommitdeletes_5}

开始提交删除操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginCommitDeletes (6 of 28) {#begincommitdeletes_6}

开始提交删除操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |

---

## BeginCommitDeletes (7 of 28) {#begincommitdeletes_7}

开始提交删除操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, int32_t sleep)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 睡眠 | 等待时间以毫秒完成操作 |

---

## BeginCommitDeletes (8 of 28) {#begincommitdeletes_8}

开始提交删除操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, int32_t sleep, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 睡眠 | 等待时间以毫秒完成操作 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginCommitDeletes (9 of 28) {#begincommitdeletes_9}

开始提交删除操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginCommitDeletes (10 of 28) {#begincommitdeletes_10}

开始提交删除操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginCommitDeletes (11 of 28) {#begincommitdeletes_11}

开始提交删除 此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息唯一标识符的集合 |

---

## BeginCommitDeletes (12 of 28) {#begincommitdeletes_12}

开始提交删除 此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息唯一标识符的集合 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginCommitDeletes (13 of 28) {#begincommitdeletes_13}

开始提交删除 此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息唯一标识符的集合 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginCommitDeletes (14 of 28) {#begincommitdeletes_14}

开始提交删除 此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |

---

## BeginCommitDeletes (15 of 28) {#begincommitdeletes_15}

开始提交删除 此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginCommitDeletes (16 of 28) {#begincommitdeletes_16}

开始提交删除 此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginCommitDeletes (17 of 28) {#begincommitdeletes_17}

开始提交删除 此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |

---

## BeginCommitDeletes (18 of 28) {#begincommitdeletes_18}

开始提交删除 此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, System::String uniqueId, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginCommitDeletes (19 of 28) {#begincommitdeletes_19}

开始提交删除 此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, System::String uniqueId, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginCommitDeletes (20 of 28) {#begincommitdeletes_20}

开始提交删除 此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息唯一标识符的集合 |

---

## BeginCommitDeletes (21 of 28) {#begincommitdeletes_21}

开始提交删除 此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息唯一标识符的集合 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginCommitDeletes (22 of 28) {#begincommitdeletes_22}

开始提交删除 此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息唯一标识符的集合 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginCommitDeletes (23 of 28) {#begincommitdeletes_23}

开始提交删除 此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::String startUid, System::String endUid)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |

---

## BeginCommitDeletes (24 of 28) {#begincommitdeletes_24}

开始提交删除 此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::String startUid, System::String endUid, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginCommitDeletes (25 of 28) {#begincommitdeletes_25}

开始提交删除 此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::String startUid, System::String endUid, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginCommitDeletes (26 of 28) {#begincommitdeletes_26}

开始提交删除 此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |

---

## BeginCommitDeletes (27 of 28) {#begincommitdeletes_27}

开始提交删除 此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::String uniqueId, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginCommitDeletes (28 of 28) {#begincommitdeletes_28}

开始提交删除 此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::String uniqueId, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

