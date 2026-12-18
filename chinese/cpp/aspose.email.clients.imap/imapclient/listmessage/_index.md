---
title: "Aspose::Email::Clients::Imap::ImapClient::ListMessage 方法"
linktitle: "ListMessage"
articleTitle: "ListMessage"
second_title: "Aspose.Email for C++"
description: "获取关于邮件的信息。"
type: docs
weight: 1580
url: /zh/cpp/aspose.email.clients.imap/imapclient/listmessage/
---

## ListMessage (1 of 8) {#listmessage_1}

获取关于邮件的信息。

**Returns:** Returns ImapMessageInfo objects

```cpp
ListMessage(int32_t sequenceNumber)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |

---

## ListMessage (2 of 8) {#listmessage_2}

获取关于邮件的信息。

**Returns:** Returns ImapMessageInfo objects

```cpp
ListMessage(int32_t sequenceNumber, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| messageExtraFields | 将要请求的消息的额外参数列表。 |

---

## ListMessage (3 of 8) {#listmessage_3}

获取关于邮件的信息。

**Returns:** Returns ImapMessageInfo objects

```cpp
ListMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |

---

## ListMessage (4 of 8) {#listmessage_4}

获取关于邮件的信息。

**Returns:** Returns ImapMessageInfo objects

```cpp
ListMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| messageExtraFields | 将要请求的消息的额外参数列表。 |

---

## ListMessage (5 of 8) {#listmessage_5}

获取关于邮件的信息。

**Returns:** Returns ImapMessageInfo objects

```cpp
ListMessage(System::SharedPtr < IConnection > connection, System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |

---

## ListMessage (6 of 8) {#listmessage_6}

获取关于邮件的信息。

**Returns:** Returns ImapMessageInfo objects

```cpp
ListMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| messageExtraFields | 将要请求的消息的额外参数列表。 |

---

## ListMessage (7 of 8) {#listmessage_7}

获取关于邮件的信息。

**Returns:** Returns ImapMessageInfo objects

```cpp
ListMessage(System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |

---

## ListMessage (8 of 8) {#listmessage_8}

获取关于邮件的信息。

**Returns:** Returns ImapMessageInfo objects

```cpp
ListMessage(System::String uniqueId, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| messageExtraFields | 将要请求的消息的额外参数列表。 |

