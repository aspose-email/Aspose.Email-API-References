---
title: "Aspose::Email::Clients::Imap::ImapClient::CopyMessage 方法"
linktitle: "CopyMessage"
articleTitle: "CopyMessage"
second_title: "Aspose.Email for C++"
description: "复制该消息"
type: docs
weight: 560
url: /zh/cpp/aspose.email.clients.imap/imapclient/copymessage/
---

## CopyMessage (1 of 4) {#copymessage_1}

复制该消息

**Returns:** If server supports UIDPLUS extension returns unique id of the copied message, otherwise returns null Please, read more https://tools.ietf.org/html/rfc4315

```cpp
CopyMessage(int32_t sequenceNumber, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| folderName | 要复制消息的文件夹名称 |

---

## CopyMessage (2 of 4) {#copymessage_2}

复制该消息

**Returns:** If server supports UIDPLUS extension returns unique id of the copied message, otherwise returns null Please, read more https://tools.ietf.org/html/rfc4315

```cpp
CopyMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| folderName | 要复制消息的文件夹名称 |

---

## CopyMessage (3 of 4) {#copymessage_3}

复制该消息

**Returns:** If server supports UIDPLUS extension returns unique id of the copied message, otherwise returns null Please, read more https://tools.ietf.org/html/rfc4315

```cpp
CopyMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |
| folderName | 要复制消息的文件夹名称 |

---

## CopyMessage (4 of 4) {#copymessage_4}

复制该消息

**Returns:** If server supports UIDPLUS extension returns unique id of the copied message, otherwise returns null Please, read more https://tools.ietf.org/html/rfc4315

```cpp
CopyMessage(System::String uniqueId, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |
| folderName | 要复制消息的文件夹名称 |

