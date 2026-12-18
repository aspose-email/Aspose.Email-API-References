---
title: "Aspose::Email::Clients::Imap::ImapClient::SaveMessage 方法"
linktitle: "SaveMessage"
articleTitle: "SaveMessage"
second_title: "Aspose.Email for C++"
description: "下载具有指定序列号的消息，并将其数据写入提供的流中"
type: docs
weight: 1730
url: /zh/cpp/aspose.email.clients.imap/imapclient/savemessage/
---

## SaveMessage (1 of 8) {#savemessage_1}

下载具有指定序列号的消息，并将其数据写入提供的流中

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
SaveMessage(int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > resultStream)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| resultStream | 用于接收消息的流 |

---

## SaveMessage (2 of 8) {#savemessage_2}

下载具有指定序列号的消息并将其数据写入本地文件

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
SaveMessage(int32_t sequenceNumber, System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| fileName | 本地文件的路径。该路径不能是目录 |

---

## SaveMessage (3 of 8) {#savemessage_3}

下载具有指定序列号的消息，并将其数据写入提供的流中

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
SaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > resultStream)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| resultStream | 用于接收消息的流 |

---

## SaveMessage (4 of 8) {#savemessage_4}

下载具有指定序列号的消息并将其数据写入本地文件

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
SaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| fileName | 本地文件的路径。该路径不能是目录 |

---

## SaveMessage (5 of 8) {#savemessage_5}

下载具有指定序列号的消息，并将其数据写入提供的流中

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
SaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::IO::Stream > resultStream)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| resultStream | 用于接收消息的流 |

---

## SaveMessage (6 of 8) {#savemessage_6}

下载具有指定序列号的消息并将其数据写入本地文件

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
SaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| fileName | 本地文件的路径。该路径不能是目录 |

---

## SaveMessage (7 of 8) {#savemessage_7}

下载具有指定序列号的消息，并将其数据写入提供的流中

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
SaveMessage(System::String uniqueId, System::SharedPtr < System::IO::Stream > resultStream)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| resultStream | 用于接收消息的流 |

---

## SaveMessage (8 of 8) {#savemessage_8}

下载具有指定序列号的消息并将其数据写入本地文件

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
SaveMessage(System::String uniqueId, System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| fileName | 本地文件的路径。该路径不能是目录 |

