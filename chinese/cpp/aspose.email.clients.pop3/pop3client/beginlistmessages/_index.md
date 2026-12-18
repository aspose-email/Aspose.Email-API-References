---
title: "Aspose::Email::Clients::Pop3::Pop3Client::BeginListMessages 方法"
linktitle: "BeginListMessages"
articleTitle: "BeginListMessages"
second_title: "Aspose.Email for C++"
description: "异步开始 ListMessages 操作"
type: docs
weight: 130
url: /zh/cpp/aspose.email.clients.pop3/pop3client/beginlistmessages/
---

## BeginListMessages (1 of 25) {#beginlistmessages_1}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages()
```

---

## BeginListMessages (2 of 25) {#beginlistmessages_2}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessages (3 of 25) {#beginlistmessages_3}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (4 of 25) {#beginlistmessages_4}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |

---

## BeginListMessages (5 of 25) {#beginlistmessages_5}

异步开始 ListMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, Pop3ListFields fields, bool closeTransaction, System::SharedPtr < Tools::Search::MailQuery > query, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| fields | 我们想获取的字段 |
| closeTransaction | 指示在检索列表之前是否必须关闭当前事务。 |
| 查询 | MailQuery 对象。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (6 of 25) {#beginlistmessages_6}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessages (7 of 25) {#beginlistmessages_7}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (8 of 25) {#beginlistmessages_8}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumberLst | 用于从服务器检索 Pop3MessageInfo 的 sequenceNumber 列表。 |

---

## BeginListMessages (9 of 25) {#beginlistmessages_9}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumberLst | 用于从服务器检索 Pop3MessageInfo 的 sequenceNumber 列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessages (10 of 25) {#beginlistmessages_10}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumberLst | 用于从服务器检索 Pop3MessageInfo 的 sequenceNumber 列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (11 of 25) {#beginlistmessages_11}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueIdLst | 用于从服务器检索 Pop3MessageInfo 的 UniqueId 列表。 |

---

## BeginListMessages (12 of 25) {#beginlistmessages_12}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueIdLst | 用于从服务器检索 Pop3MessageInfo 的 UniqueId 列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessages (13 of 25) {#beginlistmessages_13}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueIdLst | 用于从服务器检索 Pop3MessageInfo 的 UniqueId 列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (14 of 25) {#beginlistmessages_14}

异步开始 ListMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 查询 | 表示搜索查询的 MailQuery。 |

---

## BeginListMessages (15 of 25) {#beginlistmessages_15}

异步开始 ListMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < Tools::Search::MailQuery > query, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 查询 | MailQuery 对象。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessages (16 of 25) {#beginlistmessages_16}

异步开始 ListMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < Tools::Search::MailQuery > query, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 查询 | MailQuery 对象。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (17 of 25) {#beginlistmessages_17}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumberLst | 用于从服务器检索 Pop3MessageInfo 的 sequenceNumber 列表。 |

---

## BeginListMessages (18 of 25) {#beginlistmessages_18}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumberLst | 用于从服务器检索 Pop3MessageInfo 的 sequenceNumber 列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessages (19 of 25) {#beginlistmessages_19}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumberLst | 用于从服务器检索 Pop3MessageInfo 的 sequenceNumber 列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (20 of 25) {#beginlistmessages_20}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst)
```

| 参数 | 描述 |
| --- | --- |
| uniqueIdLst | 用于从服务器检索 Pop3MessageInfo 的 UniqueId 列表。 |

---

## BeginListMessages (21 of 25) {#beginlistmessages_21}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uniqueIdLst | 用于从服务器检索 Pop3MessageInfo 的 UniqueId 列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessages (22 of 25) {#beginlistmessages_22}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uniqueIdLst | 用于从服务器检索 Pop3MessageInfo 的 UniqueId 列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (23 of 25) {#beginlistmessages_23}

异步开始 ListMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| 查询 | 表示搜索查询的 MailQuery。 |

---

## BeginListMessages (24 of 25) {#beginlistmessages_24}

异步开始 ListMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < Tools::Search::MailQuery > query, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 查询 | MailQuery 对象。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessages (25 of 25) {#beginlistmessages_25}

异步开始 ListMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < Tools::Search::MailQuery > query, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 查询 | MailQuery 对象。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

