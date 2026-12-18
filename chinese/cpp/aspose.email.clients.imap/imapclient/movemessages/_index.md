---
title: "Aspose::Email::Clients::Imap::ImapClient::MoveMessages 方法"
linktitle: "MoveMessages"
articleTitle: "MoveMessages"
second_title: "Aspose.Email for C++"
description: "移动该消息"
type: docs
weight: 1650
url: /zh/cpp/aspose.email.clients.imap/imapclient/movemessages/
---

## MoveMessages (1 of 20) {#movemessages_1}

移动该消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(int32_t startSequence, int32_t endSequence, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| folderName | 要移动消息的文件夹名称 |

---

## MoveMessages (2 of 20) {#movemessages_2}

移动该消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(int32_t startSequence, int32_t endSequence, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## MoveMessages (3 of 20) {#movemessages_3}

移动该消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| folderName | 要移动消息的文件夹名称 |

---

## MoveMessages (4 of 20) {#movemessages_4}

移动该消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## MoveMessages (5 of 20) {#movemessages_5}

移动该消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |

---

## MoveMessages (6 of 20) {#movemessages_6}

移动该消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## MoveMessages (7 of 20) {#movemessages_7}

移动该消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |

---

## MoveMessages (8 of 20) {#movemessages_8}

移动该消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## MoveMessages (9 of 20) {#movemessages_9}

移动该消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |

---

## MoveMessages (10 of 20) {#movemessages_10}

移动该消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## MoveMessages (11 of 20) {#movemessages_11}

移动该消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| folderName | 要移动消息的文件夹名称 |

---

## MoveMessages (12 of 20) {#movemessages_12}

移动该消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## MoveMessages (13 of 20) {#movemessages_13}

移动该消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |

---

## MoveMessages (14 of 20) {#movemessages_14}

移动该消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## MoveMessages (15 of 20) {#movemessages_15}

移动该消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |

---

## MoveMessages (16 of 20) {#movemessages_16}

移动该消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## MoveMessages (17 of 20) {#movemessages_17}

移动该消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |

---

## MoveMessages (18 of 20) {#movemessages_18}

移动该消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## MoveMessages (19 of 20) {#movemessages_19}

移动该消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::String startUid, System::String endUid, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| folderName | 要移动消息的文件夹名称 |

---

## MoveMessages (20 of 20) {#movemessages_20}

移动该消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::String startUid, System::String endUid, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

