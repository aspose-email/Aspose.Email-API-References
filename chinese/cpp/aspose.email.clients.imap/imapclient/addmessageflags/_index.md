---
title: "Aspose::Email::Clients::Imap::ImapClient::AddMessageFlags 方法"
linktitle: "AddMessageFlags"
articleTitle: "AddMessageFlags"
second_title: "Aspose.Email for C++"
description: "向消息添加标志"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.imap/imapclient/addmessageflags/
---

## AddMessageFlags (1 of 28) {#addmessageflags_1}

向消息添加标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |

---

## AddMessageFlags (2 of 28) {#addmessageflags_2}

向消息添加标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (3 of 28) {#addmessageflags_3}

添加消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 要移除的标志 |

---

## AddMessageFlags (4 of 28) {#addmessageflags_4}

添加消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 要移除的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (5 of 28) {#addmessageflags_5}

向消息添加标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |

---

## AddMessageFlags (6 of 28) {#addmessageflags_6}

向消息添加标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (7 of 28) {#addmessageflags_7}

添加消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 要移除的标志 |

---

## AddMessageFlags (8 of 28) {#addmessageflags_8}

添加消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 要移除的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (9 of 28) {#addmessageflags_9}

添加消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 标志 | 要移除的标志 |

---

## AddMessageFlags (10 of 28) {#addmessageflags_10}

添加消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 标志 | 要移除的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (11 of 28) {#addmessageflags_11}

添加消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 要更改的标志 |

---

## AddMessageFlags (12 of 28) {#addmessageflags_12}

添加消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 要更改的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (13 of 28) {#addmessageflags_13}

添加消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 标志 | 要更改的标志 |

---

## AddMessageFlags (14 of 28) {#addmessageflags_14}

添加消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 标志 | 要更改的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (15 of 28) {#addmessageflags_15}

添加消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 要更改的标志 |

---

## AddMessageFlags (16 of 28) {#addmessageflags_16}

添加消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 要更改的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (17 of 28) {#addmessageflags_17}

向消息添加标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |

---

## AddMessageFlags (18 of 28) {#addmessageflags_18}

向消息添加标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (19 of 28) {#addmessageflags_19}

添加消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 要移除的标志 |

---

## AddMessageFlags (20 of 28) {#addmessageflags_20}

添加消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 要移除的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (21 of 28) {#addmessageflags_21}

添加消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 要更改的标志 |

---

## AddMessageFlags (22 of 28) {#addmessageflags_22}

添加消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 要更改的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (23 of 28) {#addmessageflags_23}

添加消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 要更改的标志 |

---

## AddMessageFlags (24 of 28) {#addmessageflags_24}

添加消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 要更改的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (25 of 28) {#addmessageflags_25}

添加消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 要更改的标志 |

---

## AddMessageFlags (26 of 28) {#addmessageflags_26}

添加消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 要更改的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (27 of 28) {#addmessageflags_27}

向消息添加标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |

---

## AddMessageFlags (28 of 28) {#addmessageflags_28}

向消息添加标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

