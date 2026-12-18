---
title: "Aspose::Email::Clients::Imap::ImapClient::ChangeMessageFlags 方法"
linktitle: "ChangeMessageFlags"
articleTitle: "ChangeMessageFlags"
second_title: "Aspose.Email for C++"
description: "更改消息的标志"
type: docs
weight: 520
url: /zh/cpp/aspose.email.clients.imap/imapclient/changemessageflags/
---

## ChangeMessageFlags (1 of 28) {#changemessageflags_1}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 要移除的标志 |

---

## ChangeMessageFlags (2 of 28) {#changemessageflags_2}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| 标志 | 要移除的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (3 of 28) {#changemessageflags_3}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 要移除的标志 |

---

## ChangeMessageFlags (4 of 28) {#changemessageflags_4}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 要移除的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (5 of 28) {#changemessageflags_5}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 标志 | 要移除的标志 |

---

## ChangeMessageFlags (6 of 28) {#changemessageflags_6}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| 标志 | 要移除的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (7 of 28) {#changemessageflags_7}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 要移除的标志 |

---

## ChangeMessageFlags (8 of 28) {#changemessageflags_8}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| 标志 | 要移除的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (9 of 28) {#changemessageflags_9}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 标志 | 要移除的标志 |

---

## ChangeMessageFlags (10 of 28) {#changemessageflags_10}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| 标志 | 要移除的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (11 of 28) {#changemessageflags_11}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 要更改的标志 |

---

## ChangeMessageFlags (12 of 28) {#changemessageflags_12}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 要更改的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (13 of 28) {#changemessageflags_13}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 标志 | 要更改的标志 |

---

## ChangeMessageFlags (14 of 28) {#changemessageflags_14}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| 标志 | 要更改的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (15 of 28) {#changemessageflags_15}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 要更改的标志 |

---

## ChangeMessageFlags (16 of 28) {#changemessageflags_16}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 要更改的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (17 of 28) {#changemessageflags_17}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |
| 标志 | 要更改的标志 |

---

## ChangeMessageFlags (18 of 28) {#changemessageflags_18}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |
| 标志 | 要更改的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (19 of 28) {#changemessageflags_19}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 要移除的标志 |

---

## ChangeMessageFlags (20 of 28) {#changemessageflags_20}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| 标志 | 要移除的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (21 of 28) {#changemessageflags_21}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 要更改的标志 |

---

## ChangeMessageFlags (22 of 28) {#changemessageflags_22}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | ImapMessageInfo 的集合 |
| 标志 | 要更改的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (23 of 28) {#changemessageflags_23}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 要更改的标志 |

---

## ChangeMessageFlags (24 of 28) {#changemessageflags_24}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| 标志 | 要更改的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (25 of 28) {#changemessageflags_25}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 要更改的标志 |

---

## ChangeMessageFlags (26 of 28) {#changemessageflags_26}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| 标志 | 要更改的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (27 of 28) {#changemessageflags_27}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |
| 标志 | 要更改的标志 |

---

## ChangeMessageFlags (28 of 28) {#changemessageflags_28}

更改消息的标志

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |
| 标志 | 要更改的标志 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

