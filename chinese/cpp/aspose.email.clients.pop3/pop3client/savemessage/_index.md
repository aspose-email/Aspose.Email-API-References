---
title: "Aspose::Email::Clients::Pop3::Pop3Client::SaveMessage 方法"
linktitle: "SaveMessage"
articleTitle: "SaveMessage"
second_title: "Aspose.Email for C++"
description: "获取并将消息保存为流"
type: docs
weight: 560
url: /zh/cpp/aspose.email.clients.pop3/pop3client/savemessage/
---

## SaveMessage (1 of 8) {#savemessage_1}

获取并将消息保存为流

**Returns:** void Aspose::Email::Clients::Pop3::

```cpp
SaveMessage(int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > outputStream)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| outputStream | 用于保存消息的流 |

---

## SaveMessage (2 of 8) {#savemessage_2}

获取并将消息保存到文件

**Returns:** void Aspose::Email::Clients::Pop3::

```cpp
SaveMessage(int32_t sequenceNumber, System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| fileName | 消息的文件名 |

---

## SaveMessage (3 of 8) {#savemessage_3}

获取并将消息保存为流

**Returns:** void Aspose::Email::Clients::Pop3::

```cpp
SaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > outputStream)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| outputStream | 用于保存消息的流 |

---

## SaveMessage (4 of 8) {#savemessage_4}

获取并将消息保存到文件

**Returns:** void Aspose::Email::Clients::Pop3::

```cpp
SaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| fileName | 消息的文件名 |

---

## SaveMessage (5 of 8) {#savemessage_5}

获取并将消息保存为流

**Returns:** void Aspose::Email::Clients::Pop3::

```cpp
SaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::IO::Stream > outputStream)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| outputStream | 用于保存消息的流 |

---

## SaveMessage (6 of 8) {#savemessage_6}

获取并将消息保存到文件

**Returns:** void Aspose::Email::Clients::Pop3::

```cpp
SaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| fileName | 消息的文件名 |

---

## SaveMessage (7 of 8) {#savemessage_7}

获取并将消息保存为流

**Returns:** void Aspose::Email::Clients::Pop3::

```cpp
SaveMessage(System::String uniqueId, System::SharedPtr < System::IO::Stream > outputStream)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| outputStream | 用于保存消息的流 |

---

## SaveMessage (8 of 8) {#savemessage_8}

获取并将消息保存到文件

**Returns:** void Aspose::Email::Clients::Pop3::

```cpp
SaveMessage(System::String uniqueId, System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| fileName | 消息的文件名 |

