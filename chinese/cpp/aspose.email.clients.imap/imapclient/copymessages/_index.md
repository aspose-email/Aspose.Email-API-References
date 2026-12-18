---
title: "Aspose::Email::Clients::Imap::ImapClient::CopyMessages 方法"
linktitle: "CopyMessages"
articleTitle: "CopyMessages"
second_title: "Aspose.Email for C++"
description: "复制消息"
type: docs
weight: 570
url: /zh/cpp/aspose.email.clients.imap/imapclient/copymessages/
---

## CopyMessages (1 of 11) {#copymessages_1}

复制消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CopyMessages(int32_t startSequence, int32_t endSequence, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| folderName | 要移动消息的文件夹名称 |

---

## CopyMessages (2 of 11) {#copymessages_2}

复制消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CopyMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| folderName | 要移动消息的文件夹名称 |

---

## CopyMessages (3 of 11) {#copymessages_3}

复制消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |

---

## CopyMessages (4 of 11) {#copymessages_4}

复制消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |

---

## CopyMessages (5 of 11) {#copymessages_5}

复制消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |

---

## CopyMessages (6 of 11) {#copymessages_6}

复制消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CopyMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| folderName | 要移动消息的文件夹名称 |

---

## CopyMessages (7 of 11) {#copymessages_7}

复制消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |

---

## CopyMessages (8 of 11) {#copymessages_8}

复制消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## CopyMessages (9 of 11) {#copymessages_9}

复制消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| folderName | 要移动消息的文件夹名称 |

---

## CopyMessages (10 of 11) {#copymessages_10}

复制消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| folderName | 要移动消息的文件夹名称 |

---

## CopyMessages (11 of 11) {#copymessages_11}

复制消息

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CopyMessages(System::String startUid, System::String endUid, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| folderName | 要移动消息的文件夹名称 |

