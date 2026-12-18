---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginListMessages 方法"
linktitle: "BeginListMessages"
articleTitle: "BeginListMessages"
second_title: "Aspose.Email for C++"
description: "开始在当前文件夹中异步获取消息列表"
type: docs
weight: 310
url: /zh/cpp/aspose.email.clients.imap/imapclient/beginlistmessages/
---

## BeginListMessages (1 of 44) {#beginlistmessages_1}

开始在当前文件夹中异步获取消息列表

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages()
```

---

## BeginListMessages (2 of 44) {#beginlistmessages_2}

开始获取当前文件夹中修改序列大于指定值的消息列表。请查看更多 https://tools.ietf.org/html/rfc7162

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| modificationSequence | 修改序列 |

---

## BeginListMessages (3 of 44) {#beginlistmessages_3}

开始获取当前文件夹中修改序列大于指定值的消息列表。请查看更多 https://tools.ietf.org/html/rfc7162

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| modificationSequence | 修改序列 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessages (4 of 44) {#beginlistmessages_4}

开始获取当前文件夹中修改序列大于指定值的消息列表。请查看更多 https://tools.ietf.org/html/rfc7162

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| modificationSequence | 修改序列 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (5 of 44) {#beginlistmessages_5}

开始在当前文件夹中异步获取消息列表

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessages (6 of 44) {#beginlistmessages_6}

开始在当前文件夹中异步获取消息列表

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (7 of 44) {#beginlistmessages_7}

开始获取当前文件夹中的消息列表。请查看更多 https://tools.ietf.org/html/rfc7162

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, int32_t maxNumberOfMessages)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| maxNumberOfMessages | 消息的最大数量。 |

---

## BeginListMessages (8 of 44) {#beginlistmessages_8}

开始获取当前文件夹中的消息列表。请查看更多 https://tools.ietf.org/html/rfc7162

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, int32_t maxNumberOfMessages, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| maxNumberOfMessages | 消息的最大数量。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessages (9 of 44) {#beginlistmessages_9}

开始获取当前文件夹中的消息列表。请查看更多 https://tools.ietf.org/html/rfc7162

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, int32_t maxNumberOfMessages, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| maxNumberOfMessages | 消息的最大数量。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (10 of 44) {#beginlistmessages_10}

开始获取当前文件夹中修改序列大于指定值的消息列表。请查看更多 https://tools.ietf.org/html/rfc7162

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| modificationSequence | 修改序列 |

---

## BeginListMessages (11 of 44) {#beginlistmessages_11}

开始获取当前文件夹中修改序列大于指定值的消息列表。请查看更多 https://tools.ietf.org/html/rfc7162

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, int64_t modificationSequence, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| modificationSequence | 修改序列 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessages (12 of 44) {#beginlistmessages_12}

开始获取当前文件夹中修改序列大于指定值的消息列表。请查看更多 https://tools.ietf.org/html/rfc7162

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| modificationSequence | 修改序列 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (13 of 44) {#beginlistmessages_13}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::String folderName, ImapListFields fieldsList, int32_t maxNumberOfMessages)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 用于检索消息的文件夹。 |
| fieldsList | 可以从服务器检索的字段。 |
| maxNumberOfMessages | 消息的最大数量。 |

---

## BeginListMessages (14 of 44) {#beginlistmessages_14}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::String folderName, ImapListFields fieldsList, int32_t maxNumberOfMessages, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 用于检索消息的文件夹。 |
| fieldsList | 可以从服务器检索的字段。 |
| maxNumberOfMessages | 消息的最大数量。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessages (15 of 44) {#beginlistmessages_15}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::String folderName, ImapListFields fieldsList, int32_t maxNumberOfMessages, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 用于检索消息的文件夹。 |
| fieldsList | 可以从服务器检索的字段。 |
| maxNumberOfMessages | 消息的最大数量。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (16 of 44) {#beginlistmessages_16}

开始获取当前文件夹中修改序列大于指定值的消息列表。请查看更多 https://tools.ietf.org/html/rfc7162

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::String folderName, int64_t modificationSequence, bool retrieveRecursively, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 用于检索消息的文件夹。 |
| modificationSequence | 修改序列 |
| retrieveRecursively | 指示是否需要递归检索消息。 |
| messageExtraFields | 将要请求的消息的额外参数列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (17 of 44) {#beginlistmessages_17}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 用于检索消息的文件夹。 |
| sequenceNumberLst | 用于从服务器检索 ImapMessageInfo 的序列号列表。 |

---

## BeginListMessages (18 of 44) {#beginlistmessages_18}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 用于检索消息的文件夹。 |
| sequenceNumberLst | 用于从服务器检索 ImapMessageInfo 的序列号列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessages (19 of 44) {#beginlistmessages_19}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 用于检索消息的文件夹。 |
| sequenceNumberLst | 用于从服务器检索 ImapMessageInfo 的序列号列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (20 of 44) {#beginlistmessages_20}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 用于检索消息的文件夹。 |
| uniqueIdLst | 用于从服务器检索 ImapMessageInfo 的唯一标识符列表。 |

---

## BeginListMessages (21 of 44) {#beginlistmessages_21}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 用于检索消息的文件夹。 |
| uniqueIdLst | 用于从服务器检索 ImapMessageInfo 的唯一标识符列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessages (22 of 44) {#beginlistmessages_22}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 用于检索消息的文件夹。 |
| uniqueIdLst | 用于从服务器检索 ImapMessageInfo 的唯一标识符列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (23 of 44) {#beginlistmessages_23}

开始在当前文件夹中异步获取消息列表

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < Tools::Search::MailQuery > query, int32_t maxNumberOfMessages, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 消息位置 |
| 查询 | 表示搜索查询的 MailQuery。 |
| maxNumberOfMessages | 消息的最大数量。 |
| messageExtraFields | 将要请求的消息的额外参数列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (24 of 44) {#beginlistmessages_24}

开始在当前文件夹中异步获取消息列表

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| 查询 | 表示搜索查询的 MailQuery。 |

---

## BeginListMessages (25 of 44) {#beginlistmessages_25}

开始在当前文件夹中异步获取消息列表

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < Tools::Search::MailQuery > query, int32_t maxNumberOfMessages)
```

| 参数 | 描述 |
| --- | --- |
| 查询 | 表示搜索查询的 MailQuery。 |
| maxNumberOfMessages | 消息的最大数量。 |

---

## BeginListMessages (26 of 44) {#beginlistmessages_26}

开始在当前文件夹中异步获取消息列表

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < Tools::Search::MailQuery > query, int32_t maxNumberOfMessages, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 查询 | 表示搜索查询的 MailQuery。 |
| maxNumberOfMessages | 消息的最大数量。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (27 of 44) {#beginlistmessages_27}

开始在当前文件夹中异步获取消息列表

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < Tools::Search::MailQuery > query, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 查询 | 表示搜索查询的 MailQuery。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (28 of 44) {#beginlistmessages_28}

开始在当前文件夹中异步获取消息列表

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 消息位置 |

---

## BeginListMessages (29 of 44) {#beginlistmessages_29}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, ImapListFields fieldsList, int32_t maxNumberOfMessages)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 用于检索消息的文件夹。 |
| fieldsList | 可以从服务器检索的字段。 |
| maxNumberOfMessages | 消息的最大数量。 |

---

## BeginListMessages (30 of 44) {#beginlistmessages_30}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, ImapListFields fieldsList, int32_t maxNumberOfMessages, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 用于检索消息的文件夹。 |
| fieldsList | 可以从服务器检索的字段。 |
| maxNumberOfMessages | 消息的最大数量。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessages (31 of 44) {#beginlistmessages_31}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, ImapListFields fieldsList, int32_t maxNumberOfMessages, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 用于检索消息的文件夹。 |
| fieldsList | 可以从服务器检索的字段。 |
| maxNumberOfMessages | 消息的最大数量。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (32 of 44) {#beginlistmessages_32}

开始在当前文件夹中异步获取消息列表

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 用于检索消息的文件夹。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessages (33 of 44) {#beginlistmessages_33}

开始在当前文件夹中异步获取消息列表

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 用于检索消息的文件夹。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (34 of 44) {#beginlistmessages_34}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 用于检索消息的文件夹。 |
| sequenceNumberLst | 用于从服务器检索 ImapMessageInfo 的序列号列表。 |

---

## BeginListMessages (35 of 44) {#beginlistmessages_35}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 用于检索消息的文件夹。 |
| sequenceNumberLst | 用于从服务器检索 ImapMessageInfo 的序列号列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessages (36 of 44) {#beginlistmessages_36}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 用于检索消息的文件夹。 |
| sequenceNumberLst | 用于从服务器检索 ImapMessageInfo 的序列号列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (37 of 44) {#beginlistmessages_37}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 用于检索消息的文件夹。 |
| uniqueIdLst | 用于从服务器检索 ImapMessageInfo 的唯一标识符列表。 |

---

## BeginListMessages (38 of 44) {#beginlistmessages_38}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 用于检索消息的文件夹。 |
| uniqueIdLst | 用于从服务器检索 ImapMessageInfo 的唯一标识符列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessages (39 of 44) {#beginlistmessages_39}

异步开始 ListMessages 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 用于检索消息的文件夹。 |
| uniqueIdLst | 用于从服务器检索 ImapMessageInfo 的唯一标识符列表。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (40 of 44) {#beginlistmessages_40}

开始在当前文件夹中异步获取消息列表

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 消息位置 |
| 查询 | 表示搜索查询的 MailQuery。 |

---

## BeginListMessages (41 of 44) {#beginlistmessages_41}

开始在当前文件夹中异步获取消息列表

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::SharedPtr < Tools::Search::MailQuery > query, int32_t maxNumberOfMessages)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 消息位置 |
| 查询 | 表示搜索查询的 MailQuery。 |
| maxNumberOfMessages | 消息的最大数量。 |

---

## BeginListMessages (42 of 44) {#beginlistmessages_42}

开始在当前文件夹中异步获取消息列表

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::SharedPtr < Tools::Search::MailQuery > query, int32_t maxNumberOfMessages, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 消息位置 |
| 查询 | 表示搜索查询的 MailQuery。 |
| maxNumberOfMessages | 消息的最大数量。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginListMessages (43 of 44) {#beginlistmessages_43}

开始在当前文件夹中异步获取消息列表

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::SharedPtr < Tools::Search::MailQuery > query, int32_t maxNumberOfMessages, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 消息位置 |
| 查询 | 表示搜索查询的 MailQuery。 |
| maxNumberOfMessages | 消息的最大数量。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginListMessages (44 of 44) {#beginlistmessages_44}

开始异步获取消息列表

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::SharedPtr < Tools::Search::MailQuery > query, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 消息位置 |
| 查询 | 表示搜索查询的 MailQuery。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

