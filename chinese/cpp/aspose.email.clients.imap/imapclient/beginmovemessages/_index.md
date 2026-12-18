---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginMoveMessages 方法"
linktitle: "BeginMoveMessages"
articleTitle: "BeginMoveMessages"
second_title: "Aspose.Email for C++"
description: "开始异步移动。"
type: docs
weight: 370
url: /zh/cpp/aspose.email.clients.imap/imapclient/beginmovemessages/
---

## BeginMoveMessages (1 of 60) {#beginmovemessages_1}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(int32_t startSequence, int32_t endSequence, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| folderName | 要移动消息的文件夹名称 |

---

## BeginMoveMessages (2 of 60) {#beginmovemessages_2}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(int32_t startSequence, int32_t endSequence, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## BeginMoveMessages (3 of 60) {#beginmovemessages_3}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(int32_t startSequence, int32_t endSequence, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessages (4 of 60) {#beginmovemessages_4}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(int32_t startSequence, int32_t endSequence, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessages (5 of 60) {#beginmovemessages_5}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(int32_t startSequence, int32_t endSequence, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessages (6 of 60) {#beginmovemessages_6}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(int32_t startSequence, int32_t endSequence, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessages (7 of 60) {#beginmovemessages_7}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| folderName | 要移动消息的文件夹名称 |

---

## BeginMoveMessages (8 of 60) {#beginmovemessages_8}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## BeginMoveMessages (9 of 60) {#beginmovemessages_9}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessages (10 of 60) {#beginmovemessages_10}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessages (11 of 60) {#beginmovemessages_11}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessages (12 of 60) {#beginmovemessages_12}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginMoveMessages (13 of 60) {#beginmovemessages_13}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |

---

## BeginMoveMessages (14 of 60) {#beginmovemessages_14}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## BeginMoveMessages (15 of 60) {#beginmovemessages_15}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessages (16 of 60) {#beginmovemessages_16}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessages (17 of 60) {#beginmovemessages_17}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessages (18 of 60) {#beginmovemessages_18}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessages (19 of 60) {#beginmovemessages_19}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |

---

## BeginMoveMessages (20 of 60) {#beginmovemessages_20}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## BeginMoveMessages (21 of 60) {#beginmovemessages_21}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessages (22 of 60) {#beginmovemessages_22}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessages (23 of 60) {#beginmovemessages_23}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessages (24 of 60) {#beginmovemessages_24}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessages (25 of 60) {#beginmovemessages_25}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |

---

## BeginMoveMessages (26 of 60) {#beginmovemessages_26}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## BeginMoveMessages (27 of 60) {#beginmovemessages_27}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessages (28 of 60) {#beginmovemessages_28}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessages (29 of 60) {#beginmovemessages_29}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessages (30 of 60) {#beginmovemessages_30}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessages (31 of 60) {#beginmovemessages_31}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| folderName | 要移动消息的文件夹名称 |

---

## BeginMoveMessages (32 of 60) {#beginmovemessages_32}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## BeginMoveMessages (33 of 60) {#beginmovemessages_33}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessages (34 of 60) {#beginmovemessages_34}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessages (35 of 60) {#beginmovemessages_35}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessages (36 of 60) {#beginmovemessages_36}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginMoveMessages (37 of 60) {#beginmovemessages_37}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |

---

## BeginMoveMessages (38 of 60) {#beginmovemessages_38}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## BeginMoveMessages (39 of 60) {#beginmovemessages_39}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessages (40 of 60) {#beginmovemessages_40}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessages (41 of 60) {#beginmovemessages_41}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessages (42 of 60) {#beginmovemessages_42}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessages (43 of 60) {#beginmovemessages_43}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |

---

## BeginMoveMessages (44 of 60) {#beginmovemessages_44}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## BeginMoveMessages (45 of 60) {#beginmovemessages_45}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessages (46 of 60) {#beginmovemessages_46}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessages (47 of 60) {#beginmovemessages_47}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessages (48 of 60) {#beginmovemessages_48}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessages (49 of 60) {#beginmovemessages_49}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |

---

## BeginMoveMessages (50 of 60) {#beginmovemessages_50}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## BeginMoveMessages (51 of 60) {#beginmovemessages_51}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessages (52 of 60) {#beginmovemessages_52}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessages (53 of 60) {#beginmovemessages_53}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessages (54 of 60) {#beginmovemessages_54}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessages (55 of 60) {#beginmovemessages_55}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::String startUid, System::String endUid, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| folderName | 要移动消息的文件夹名称 |

---

## BeginMoveMessages (56 of 60) {#beginmovemessages_56}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::String startUid, System::String endUid, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## BeginMoveMessages (57 of 60) {#beginmovemessages_57}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::String startUid, System::String endUid, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessages (58 of 60) {#beginmovemessages_58}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::String startUid, System::String endUid, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessages (59 of 60) {#beginmovemessages_59}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::String startUid, System::String endUid, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessages (60 of 60) {#beginmovemessages_60}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::String startUid, System::String endUid, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

