---
title: "Aspose::Email::Clients::Imap::ImapClient::DeleteMessage 方法"
linktitle: "DeleteMessage"
articleTitle: "DeleteMessage"
second_title: "Aspose.Email for C++"
description: "将具有指定序列号的消息标记为已删除"
type: docs
weight: 600
url: /zh/cpp/aspose.email.clients.imap/imapclient/deletemessage/
---

## DeleteMessage (1 of 12) {#deletemessage_1}

将具有指定序列号的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(int32_t sequenceNumber)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |

---

## DeleteMessage (2 of 12) {#deletemessage_2}

将具有指定序列号的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(int32_t sequenceNumber, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessage (3 of 12) {#deletemessage_3}

将具有指定序列号的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |

---

## DeleteMessage (4 of 12) {#deletemessage_4}

将具有指定序列号的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessage (5 of 12) {#deletemessage_5}

将具有指定序列号的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |

---

## DeleteMessage (6 of 12) {#deletemessage_6}

将具有指定唯一标识符的消息标记为已删除，并在用户指定时提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessage (7 of 12) {#deletemessage_7}

将具有指定唯一标识符的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessage (8 of 12) {#deletemessage_8}

将具有指定唯一标识符的消息标记为已删除，并在用户指定时提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, int64_t modificationSequence, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessage (9 of 12) {#deletemessage_9}

将具有指定序列号的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |

---

## DeleteMessage (10 of 12) {#deletemessage_10}

将具有指定唯一标识符的消息标记为已删除，并在用户指定时提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(System::String uniqueId, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessage (11 of 12) {#deletemessage_11}

将具有指定唯一标识符的消息标记为已删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(System::String uniqueId, int64_t modificationSequence)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessage (12 of 12) {#deletemessage_12}

将具有指定唯一标识符的消息标记为已删除，并在用户指定时提交删除。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(System::String uniqueId, int64_t modificationSequence, bool commitNow)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |
| modificationSequence | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| commitNow | 定义是否必须立即提交消息。请阅读更多 https://tools.ietf.org/html/rfc4315 |

