---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginCopyMessages 方法"
linktitle: "BeginCopyMessages"
articleTitle: "BeginCopyMessages"
second_title: "Aspose.Email for C++"
description: "异步开始复制操作。"
type: docs
weight: 130
url: /zh/cpp/aspose.email.clients.imap/imapclient/begincopymessages/
---

## BeginCopyMessages (1 of 30) {#begincopymessages_1}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(int32_t startSequence, int32_t endSequence, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| folderName | 要移动消息的文件夹名称 |

---

## BeginCopyMessages (2 of 30) {#begincopymessages_2}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(int32_t startSequence, int32_t endSequence, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginCopyMessages (3 of 30) {#begincopymessages_3}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(int32_t startSequence, int32_t endSequence, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginCopyMessages (4 of 30) {#begincopymessages_4}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| folderName | 要移动消息的文件夹名称 |

---

## BeginCopyMessages (5 of 30) {#begincopymessages_5}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginCopyMessages (6 of 30) {#begincopymessages_6}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginCopyMessages (7 of 30) {#begincopymessages_7}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |

---

## BeginCopyMessages (8 of 30) {#begincopymessages_8}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginCopyMessages (9 of 30) {#begincopymessages_9}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginCopyMessages (10 of 30) {#begincopymessages_10}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |

---

## BeginCopyMessages (11 of 30) {#begincopymessages_11}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginCopyMessages (12 of 30) {#begincopymessages_12}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginCopyMessages (13 of 30) {#begincopymessages_13}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |

---

## BeginCopyMessages (14 of 30) {#begincopymessages_14}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginCopyMessages (15 of 30) {#begincopymessages_15}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginCopyMessages (16 of 30) {#begincopymessages_16}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| folderName | 要移动消息的文件夹名称 |

---

## BeginCopyMessages (17 of 30) {#begincopymessages_17}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginCopyMessages (18 of 30) {#begincopymessages_18}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginCopyMessages (19 of 30) {#begincopymessages_19}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |

---

## BeginCopyMessages (20 of 30) {#begincopymessages_20}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginCopyMessages (21 of 30) {#begincopymessages_21}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginCopyMessages (22 of 30) {#begincopymessages_22}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |

---

## BeginCopyMessages (23 of 30) {#begincopymessages_23}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginCopyMessages (24 of 30) {#begincopymessages_24}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginCopyMessages (25 of 30) {#begincopymessages_25}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |

---

## BeginCopyMessages (26 of 30) {#begincopymessages_26}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginCopyMessages (27 of 30) {#begincopymessages_27}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginCopyMessages (28 of 30) {#begincopymessages_28}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::String startUid, System::String endUid, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| folderName | 要移动消息的文件夹名称 |

---

## BeginCopyMessages (29 of 30) {#begincopymessages_29}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::String startUid, System::String endUid, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginCopyMessages (30 of 30) {#begincopymessages_30}

异步开始复制操作。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::String startUid, System::String endUid, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

