---
title: "Aspose::Email::Clients::Imap::ImapClient::UndeleteMessage 方法"
linktitle: "UndeleteMessage"
articleTitle: "UndeleteMessage"
second_title: "Aspose.Email for C++"
description: "将具有指定序列号的消息标记为未删除"
type: docs
weight: 2090
url: /zh/cpp/aspose.email.clients.imap/imapclient/undeletemessage/
---

## UndeleteMessage (1 of 8) {#undeletemessage_1}

将具有指定序列号的消息标记为未删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
UndeleteMessage(int32_t sequenceNumber)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |

---

## UndeleteMessage (2 of 8) {#undeletemessage_2}

将具有指定序列号的消息标记为未删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
UndeleteMessage(int32_t sequenceNumber, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## UndeleteMessage (3 of 8) {#undeletemessage_3}

将具有指定序列号的消息标记为未删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
UndeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |

---

## UndeleteMessage (4 of 8) {#undeletemessage_4}

将具有指定序列号的消息标记为未删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
UndeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## UndeleteMessage (5 of 8) {#undeletemessage_5}

将具有指定序列号的消息标记为未删除。

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
UndeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |

---

## UndeleteMessage (6 of 8) {#undeletemessage_6}

将具有指定序列号的消息标记为未删除。

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
UndeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## UndeleteMessage (7 of 8) {#undeletemessage_7}

将具有指定序列号的消息标记为未删除。

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
UndeleteMessage(System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |

---

## UndeleteMessage (8 of 8) {#undeletemessage_8}

将具有指定序列号的消息标记为未删除。

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
UndeleteMessage(System::String uniqueId, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

