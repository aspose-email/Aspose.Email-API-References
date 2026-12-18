---
title: "Aspose::Email::Clients::Imap::ImapClient::DeleteMessages 方法"
linktitle: "DeleteMessages"
articleTitle: "DeleteMessages"
second_title: "Aspose.Email for C++"
description: "将具有指定序列号的消息标记为已删除"
type: docs
weight: 610
url: /zh/cpp/aspose.email.clients.imap/imapclient/deletemessages/
---

## DeleteMessages (1 of 32) {#deletemessages_1}

将具有指定序列号的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(int32_t startSequence, int32_t endSequence)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |

---

## DeleteMessages (2 of 32) {#deletemessages_2}

将具有指定序列号的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(int32_t startSequence, int32_t endSequence, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessages (3 of 32) {#deletemessages_3}

将具有指定序列号的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |

---

## DeleteMessages (4 of 32) {#deletemessages_4}

将具有指定序列号的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startSequence | 消息列表的起始序列号 |
| endSequence | 消息列表的结束序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessages (5 of 32) {#deletemessages_5}

将具有指定序列号的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |

---

## DeleteMessages (6 of 32) {#deletemessages_6}

将具有指定序列号的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceSet | 消息的序列号集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessages (7 of 32) {#deletemessages_7}

将具有指定序列号的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |

---

## DeleteMessages (8 of 32) {#deletemessages_8}

将具有指定唯一标识符的消息标记为已删除，并在用户指定时提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessages (9 of 32) {#deletemessages_9}

将具有指定唯一标识符的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessages (10 of 32) {#deletemessages_10}

将具有指定唯一标识符的消息标记为已删除，并在用户指定时提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessages (11 of 32) {#deletemessages_11}

将具有指定序列号的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |

---

## DeleteMessages (12 of 32) {#deletemessages_12}

将具有指定唯一标识符的消息标记为已删除，并在用户指定时提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessages (13 of 32) {#deletemessages_13}

将具有指定唯一标识符的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessages (14 of 32) {#deletemessages_14}

将具有指定唯一标识符的消息标记为已删除，并在用户指定时提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息的 UID 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessages (15 of 32) {#deletemessages_15}

将具有指定序列号的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |

---

## DeleteMessages (16 of 32) {#deletemessages_16}

将具有指定唯一标识符的消息标记为已删除，并在用户指定时提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessages (17 of 32) {#deletemessages_17}

将具有指定唯一标识符的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessages (18 of 32) {#deletemessages_18}

将具有指定唯一标识符的消息标记为已删除，并在用户指定时提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, int64_t modificationSequence, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessages (19 of 32) {#deletemessages_19}

将具有指定序列号的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |

---

## DeleteMessages (20 of 32) {#deletemessages_20}

将具有指定序列号的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| sequenceSet | 消息的序列号集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessages (21 of 32) {#deletemessages_21}

将具有指定序列号的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |

---

## DeleteMessages (22 of 32) {#deletemessages_22}

将具有指定唯一标识符的消息标记为已删除，并在用户指定时提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessages (23 of 32) {#deletemessages_23}

将具有指定唯一标识符的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessages (24 of 32) {#deletemessages_24}

将具有指定唯一标识符的消息标记为已删除，并在用户指定时提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| messageInfoSet | 用于删除的 ImapMessageInfo 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessages (25 of 32) {#deletemessages_25}

将具有指定序列号的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |

---

## DeleteMessages (26 of 32) {#deletemessages_26}

将具有指定唯一标识符的消息标记为已删除，并在用户指定时提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessages (27 of 32) {#deletemessages_27}

将具有指定唯一标识符的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessages (28 of 32) {#deletemessages_28}

将具有指定唯一标识符的消息标记为已删除，并在用户指定时提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息的 UID 集合 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessages (29 of 32) {#deletemessages_29}

将具有指定序列号的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::String startUid, System::String endUid)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |

---

## DeleteMessages (30 of 32) {#deletemessages_30}

将具有指定唯一标识符的消息标记为已删除，并在用户指定时提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::String startUid, System::String endUid, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessages (31 of 32) {#deletemessages_31}

将具有指定唯一标识符的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::String startUid, System::String endUid, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessages (32 of 32) {#deletemessages_32}

将具有指定唯一标识符的消息标记为已删除，并在用户指定时提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::String startUid, System::String endUid, int64_t modificationSequence, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

