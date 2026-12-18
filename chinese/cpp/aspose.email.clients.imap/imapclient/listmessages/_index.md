---
title: "Aspose::Email::Clients::Imap::ImapClient::ListMessages 方法"
linktitle: "ListMessages"
articleTitle: "ListMessages"
second_title: "Aspose.Email for C++"
description: "获取当前文件夹中的邮件列表"
type: docs
weight: 1590
url: /zh/cpp/aspose.email.clients.imap/imapclient/listmessages/
---

## ListMessages (1 of 27) {#listmessages_1}

获取当前文件夹中的邮件列表

**Returns:** Collection of ImapMessageInfo objects

```cpp
ListMessages()
```

---

## ListMessages (2 of 27) {#listmessages_2}

获取当前文件夹中的邮件列表

**Returns:** Collection of ImapMessageInfo objects

```cpp
ListMessages(bool retrieveRecursively)
```

| 参数 | 描述 |
| --- | --- |
| retrieveRecursively | 指示是否需要递归检索消息。 |

---

## ListMessages (3 of 27) {#listmessages_3}

获取当前文件夹中的消息列表。

**Returns:** Collection of ImapMessageInfo representing the messages information.

```cpp
ListMessages(int32_t maxNumberOfMessages)
```

| 参数 | 描述 |
| --- | --- |
| maxNumberOfMessages | 消息的最大数量。 |

---

## ListMessages (4 of 27) {#listmessages_4}

获取当前文件夹中修改序列大于指定值的消息列表。请参阅更多 https://tools.ietf.org/html/rfc7162

**Returns:** Collection of ImapMessageInfo representing the messages information.

```cpp
ListMessages(int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| modificationSequence | 修改序列 |

---

## ListMessages (5 of 27) {#listmessages_5}

获取当前文件夹中的邮件列表

**Returns:** Collection of ImapMessageInfo objects

```cpp
ListMessages(System::SharedPtr < IConnection > connection)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |

---

## ListMessages (6 of 27) {#listmessages_6}

获取当前文件夹中的邮件列表

**Returns:** Collection of ImapMessageInfo objects

```cpp
ListMessages(System::SharedPtr < IConnection > connection, bool retrieveRecursively)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| retrieveRecursively | 指示是否需要递归检索消息。 |

---

## ListMessages (7 of 27) {#listmessages_7}

获取当前文件夹中的消息列表。

**Returns:** Collection of ImapMessageInfo representing the messages information.

```cpp
ListMessages(System::SharedPtr < IConnection > connection, int32_t maxNumberOfMessages)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| maxNumberOfMessages | 消息的最大数量。 |

---

## ListMessages (8 of 27) {#listmessages_8}

获取当前文件夹中修改序列大于指定值的消息列表。请参阅更多 https://tools.ietf.org/html/rfc7162

**Returns:** Collection of ImapMessageInfo representing the messages information.

```cpp
ListMessages(System::SharedPtr < IConnection > connection, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| modificationSequence | 修改序列 |

---

## ListMessages (9 of 27) {#listmessages_9}

获取当前文件夹中的消息列表。

**Returns:** Collection of ImapMessageInfo objects.

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 查询 | 表示搜索查询的 MailQuery。 |

---

## ListMessages (10 of 27) {#listmessages_10}

获取当前文件夹中的消息列表。

**Returns:** Collection of ImapMessageInfo objects.

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < Tools::Search::MailQuery > query, int32_t maxNumberOfMessages)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 查询 | 表示搜索查询的 MailQuery。 |
| maxNumberOfMessages | 消息的最大数量。 |

---

## ListMessages (11 of 27) {#listmessages_11}

获取指定文件夹中的消息列表

**Returns:** Collection of ImapMessageInfo objects

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 用于检索消息的文件夹。 |

---

## ListMessages (12 of 27) {#listmessages_12}

获取指定文件夹中的消息列表

**Returns:** Collection of ImapMessageInfo objects

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::String folderName, bool retrieveRecursively)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 用于检索消息的文件夹。 |
| retrieveRecursively | 指示是否需要递归检索消息。 |

---

## ListMessages (13 of 27) {#listmessages_13}

列出消息。获取每条消息的信息

**Returns:** ImapMessageInfoCollection

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::String folderName, ImapListFields fieldsList, int32_t maxNumberOfMessages)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 用于检索消息的文件夹。 |
| fieldsList | 可以从服务器检索的字段。 |
| maxNumberOfMessages | 消息的最大数量。 |

---

## ListMessages (14 of 27) {#listmessages_14}

获取指定文件夹中的消息列表

**Returns:** Collection of ImapMessageInfo objects

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::String folderName, int64_t modificationSequence, bool retrieveRecursively, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 用于检索消息的文件夹。 |
| modificationSequence | 修改序列 |
| retrieveRecursively | 指示是否需要递归检索消息。 |
| messageExtraFields | 将要请求的消息的额外参数列表。 |

---

## ListMessages (15 of 27) {#listmessages_15}

列出消息。获取每条消息的信息

**Returns:** ImapMessageInfoCollection

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 用于检索消息的文件夹。 |
| sequenceNumberLst | 用于从服务器检索 ImapMessageInfo 的序列号列表。 |

---

## ListMessages (16 of 27) {#listmessages_16}

列出消息。获取每条消息的信息

**Returns:** ImapMessageInfoCollection

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 用于检索消息的文件夹。 |
| uniqueIdLst | 用于从服务器检索 ImapMessageInfo 的唯一标识符列表。 |

---

## ListMessages (17 of 27) {#listmessages_17}

获取当前文件夹中的消息列表。

**Returns:** Collection of ImapMessageInfo objects.

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < Tools::Search::MailQuery > query, int32_t maxNumberOfMessages)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 消息位置 |
| 查询 | 表示搜索查询的 MailQuery。 |
| maxNumberOfMessages | 消息的最大数量。 |

---

## ListMessages (18 of 27) {#listmessages_18}

获取当前文件夹中的邮件列表

**Returns:** Collection of ImapMessageInfo objects

```cpp
ListMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields)
```

| 参数 | 描述 |
| --- | --- |
| messageExtraFields | 将要请求的消息的额外参数列表。 |

---

## ListMessages (19 of 27) {#listmessages_19}

获取当前文件夹中的消息列表。

**Returns:** Collection of ImapMessageInfo objects.

```cpp
ListMessages(System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| 查询 | 表示搜索查询的 MailQuery。 |

---

## ListMessages (20 of 27) {#listmessages_20}

获取当前文件夹中的消息列表。

**Returns:** Collection of ImapMessageInfo objects.

```cpp
ListMessages(System::SharedPtr < Tools::Search::MailQuery > query, int32_t maxNumberOfMessages)
```

| 参数 | 描述 |
| --- | --- |
| 查询 | 表示搜索查询的 MailQuery。 |
| maxNumberOfMessages | 消息的最大数量。 |

---

## ListMessages (21 of 27) {#listmessages_21}

获取指定文件夹中的消息列表

**Returns:** Collection of ImapMessageInfo objects

```cpp
ListMessages(System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 用于检索消息的文件夹。 |

---

## ListMessages (22 of 27) {#listmessages_22}

获取指定文件夹中的消息列表

**Returns:** Collection of ImapMessageInfo objects

```cpp
ListMessages(System::String folderName, bool retrieveRecursively)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 用于检索消息的文件夹。 |
| retrieveRecursively | 指示是否需要递归检索消息。 |

---

## ListMessages (23 of 27) {#listmessages_23}

获取指定文件夹中的消息列表

**Returns:** Collection of ImapMessageInfo objects

```cpp
ListMessages(System::String folderName, bool retrieveRecursively, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 用于检索消息的文件夹。 |
| retrieveRecursively | 指示是否需要递归检索消息。 |
| messageExtraFields | 将要请求的消息的额外参数列表。 |

---

## ListMessages (24 of 27) {#listmessages_24}

列出消息。获取每条消息的信息

**Returns:** ImapMessageInfoCollection

```cpp
ListMessages(System::String folderName, ImapListFields fieldsList, int32_t maxNumberOfMessages)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 用于检索消息的文件夹。 |
| fieldsList | 可以从服务器检索的字段。 |
| maxNumberOfMessages | 消息的最大数量。 |

---

## ListMessages (25 of 27) {#listmessages_25}

列出消息。获取每条消息的信息

**Returns:** ImapMessageInfoCollection

```cpp
ListMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 用于检索消息的文件夹。 |
| sequenceNumberLst | 用于从服务器检索 ImapMessageInfo 的序列号列表。 |

---

## ListMessages (26 of 27) {#listmessages_26}

列出消息。获取每条消息的信息

**Returns:** ImapMessageInfoCollection

```cpp
ListMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 用于检索消息的文件夹。 |
| uniqueIdLst | 用于从服务器检索 ImapMessageInfo 的唯一标识符列表。 |

---

## ListMessages (27 of 27) {#listmessages_27}

获取当前文件夹中的消息列表。

**Returns:** Collection of ImapMessageInfo objects.

```cpp
ListMessages(System::String folderName, System::SharedPtr < Tools::Search::MailQuery > query, int32_t maxNumberOfMessages)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 消息位置 |
| 查询 | 表示搜索查询的 MailQuery。 |
| maxNumberOfMessages | 消息的最大数量。 |

