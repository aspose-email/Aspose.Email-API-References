---
title: "Aspose::Email::Clients::Imap::ImapClient::FetchMessage 方法"
linktitle: "FetchMessage"
articleTitle: "FetchMessage"
second_title: "Aspose.Email for C++"
description: "获取消息"
type: docs
weight: 1120
url: /zh/cpp/aspose.email.clients.imap/imapclient/fetchmessage/
---

## FetchMessage (1 of 6) {#fetchmessage_1}

获取消息

**Returns:** MailMessage that represents e-mail message

```cpp
FetchMessage(int32_t sequenceNumber)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |

---

## FetchMessage (2 of 6) {#fetchmessage_2}

获取消息

**Returns:** MailMessage that represents e-mail message

```cpp
FetchMessage(int32_t sequenceNumber, bool ignoreAttachment)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| ignoreAttachment | 一个值，用于定义是否不加载附件。如果设置为 true，则仅获取消息头、消息正文和附件信息。附件内容不被加载 |

---

## FetchMessage (3 of 6) {#fetchmessage_3}

获取消息

**Returns:** MailMessage that represents e-mail message

```cpp
FetchMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |

---

## FetchMessage (4 of 6) {#fetchmessage_4}

获取消息

**Returns:** MailMessage that represents e-mail message

```cpp
FetchMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, bool ignoreAttachment)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| ignoreAttachment | 一个值，用于定义是否不加载附件。如果设置为 true，则仅获取消息头、消息正文和附件信息。附件内容不被加载 |

---

## FetchMessage (5 of 6) {#fetchmessage_5}

获取消息

**Returns:** MailMessage that represents e-mail message

```cpp
FetchMessage(System::SharedPtr < IConnection > connection, System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识 |

---

## FetchMessage (6 of 6) {#fetchmessage_6}

获取消息

**Returns:** MailMessage that represents e-mail message

```cpp
FetchMessage(System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识 |

