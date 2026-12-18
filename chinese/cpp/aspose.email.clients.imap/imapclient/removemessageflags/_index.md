---
title: "Aspose::Email::Clients::Imap::ImapClient::RemoveMessageFlags 方法"
linktitle: "RemoveMessageFlags"
articleTitle: "RemoveMessageFlags"
second_title: "Aspose.Email for C++"
description: "移除该消息的标志"
type: docs
weight: 1680
url: /zh/cpp/aspose.email.clients.imap/imapclient/removemessageflags/
---

## RemoveMessageFlags (1 of 28) {#removemessageflags_1}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |

---

## RemoveMessageFlags (2 of 28) {#removemessageflags_2}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (3 of 28) {#removemessageflags_3}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 要移除的标志 |

---

## RemoveMessageFlags (4 of 28) {#removemessageflags_4}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 要移除的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (5 of 28) {#removemessageflags_5}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |

---

## RemoveMessageFlags (6 of 28) {#removemessageflags_6}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (7 of 28) {#removemessageflags_7}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 要移除的标志 |

---

## RemoveMessageFlags (8 of 28) {#removemessageflags_8}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 要移除的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (9 of 28) {#removemessageflags_9}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 标志 | 要移除的标志 |

---

## RemoveMessageFlags (10 of 28) {#removemessageflags_10}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 标志 | 要移除的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (11 of 28) {#removemessageflags_11}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 要更改的标志 |

---

## RemoveMessageFlags (12 of 28) {#removemessageflags_12}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 要更改的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (13 of 28) {#removemessageflags_13}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 标志 | 要更改的标志 |

---

## RemoveMessageFlags (14 of 28) {#removemessageflags_14}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 标志 | 要更改的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (15 of 28) {#removemessageflags_15}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 要更改的标志 |

---

## RemoveMessageFlags (16 of 28) {#removemessageflags_16}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 要更改的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (17 of 28) {#removemessageflags_17}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |

---

## RemoveMessageFlags (18 of 28) {#removemessageflags_18}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (19 of 28) {#removemessageflags_19}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 要移除的标志 |

---

## RemoveMessageFlags (20 of 28) {#removemessageflags_20}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 要移除的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (21 of 28) {#removemessageflags_21}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 要更改的标志 |

---

## RemoveMessageFlags (22 of 28) {#removemessageflags_22}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 要更改的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (23 of 28) {#removemessageflags_23}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 要更改的标志 |

---

## RemoveMessageFlags (24 of 28) {#removemessageflags_24}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 要更改的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (25 of 28) {#removemessageflags_25}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 要更改的标志 |

---

## RemoveMessageFlags (26 of 28) {#removemessageflags_26}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 要更改的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (27 of 28) {#removemessageflags_27}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |

---

## RemoveMessageFlags (28 of 28) {#removemessageflags_28}

移除该消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |
| 标志 | 要添加的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

