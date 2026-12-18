---
title: "Aspose::Email::Clients::Imap::ImapClient::MoveMessage 方法"
linktitle: "MoveMessage"
articleTitle: "MoveMessage"
second_title: "Aspose.Email for C++"
description: "移动该消息"
type: docs
weight: 1640
url: /zh/cpp/aspose.email.clients.imap/imapclient/movemessage/
---

## MoveMessage (1 of 8) {#movemessage_1}

移动该消息

**Returns:** System::String Aspose::Email::Clients::Imap::

```cpp
MoveMessage(int32_t sequenceNumber, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| folderName | 要移动消息的文件夹名称 |

---

## MoveMessage (2 of 8) {#movemessage_2}

移动该消息

**Returns:** System::String Aspose::Email::Clients::Imap::

```cpp
MoveMessage(int32_t sequenceNumber, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## MoveMessage (3 of 8) {#movemessage_3}

移动该消息

**Returns:** System::String Aspose::Email::Clients::Imap::

```cpp
MoveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| folderName | 要移动消息的文件夹名称 |

---

## MoveMessage (4 of 8) {#movemessage_4}

移动该消息

**Returns:** System::String Aspose::Email::Clients::Imap::

```cpp
MoveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## MoveMessage (5 of 8) {#movemessage_5}

移动该消息

**Returns:** System::String Aspose::Email::Clients::Imap::

```cpp
MoveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |
| folderName | 要移动消息的文件夹名称 |

---

## MoveMessage (6 of 8) {#movemessage_6}

移动该消息

**Returns:** System::String Aspose::Email::Clients::Imap::

```cpp
MoveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

---

## MoveMessage (7 of 8) {#movemessage_7}

移动该消息

**Returns:** System::String Aspose::Email::Clients::Imap::

```cpp
MoveMessage(System::String uniqueId, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |
| folderName | 要移动消息的文件夹名称 |

---

## MoveMessage (8 of 8) {#movemessage_8}

移动该消息

**Returns:** System::String Aspose::Email::Clients::Imap::

```cpp
MoveMessage(System::String uniqueId, System::String folderName, bool commitDeletions)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |
| folderName | 要移动消息的文件夹名称 |
| commitDeletions | 指定是否应提交删除操作。 |

