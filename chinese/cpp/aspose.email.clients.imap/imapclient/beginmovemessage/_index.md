---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginMoveMessage 方法"
linktitle: "BeginMoveMessage"
articleTitle: "BeginMoveMessage"
second_title: "Aspose.Email for C++"
description: "开始异步移动。"
type: docs
weight: 360
url: /zh/cpp/aspose.email.clients.imap/imapclient/beginmovemessage/
---

## BeginMoveMessage (1 of 24) {#beginmovemessage_1}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(int32_t sequenceNumber, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| folderName | 要移动消息的文件夹名称 |

---

## BeginMoveMessage (2 of 24) {#beginmovemessage_2}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(int32_t sequenceNumber, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## BeginMoveMessage (3 of 24) {#beginmovemessage_3}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(int32_t sequenceNumber, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessage (4 of 24) {#beginmovemessage_4}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(int32_t sequenceNumber, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessage (5 of 24) {#beginmovemessage_5}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(int32_t sequenceNumber, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessage (6 of 24) {#beginmovemessage_6}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(int32_t sequenceNumber, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessage (7 of 24) {#beginmovemessage_7}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| folderName | 要移动消息的文件夹名称 |

---

## BeginMoveMessage (8 of 24) {#beginmovemessage_8}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## BeginMoveMessage (9 of 24) {#beginmovemessage_9}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessage (10 of 24) {#beginmovemessage_10}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessage (11 of 24) {#beginmovemessage_11}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessage (12 of 24) {#beginmovemessage_12}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessage (13 of 24) {#beginmovemessage_13}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| folderName | 要移动消息的文件夹名称 |

---

## BeginMoveMessage (14 of 24) {#beginmovemessage_14}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## BeginMoveMessage (15 of 24) {#beginmovemessage_15}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessage (16 of 24) {#beginmovemessage_16}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessage (17 of 24) {#beginmovemessage_17}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessage (18 of 24) {#beginmovemessage_18}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessage (19 of 24) {#beginmovemessage_19}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::String uniqueId, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| folderName | 要移动消息的文件夹名称 |

---

## BeginMoveMessage (20 of 24) {#beginmovemessage_20}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::String uniqueId, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## BeginMoveMessage (21 of 24) {#beginmovemessage_21}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::String uniqueId, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessage (22 of 24) {#beginmovemessage_22}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::String uniqueId, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveMessage (23 of 24) {#beginmovemessage_23}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::String uniqueId, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveMessage (24 of 24) {#beginmovemessage_24}

开始异步移动。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::String uniqueId, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| folderName | 要移动消息的文件夹名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

