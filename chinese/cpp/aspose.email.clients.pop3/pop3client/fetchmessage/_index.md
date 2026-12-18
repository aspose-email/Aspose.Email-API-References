---
title: "Aspose::Email::Clients::Pop3::Pop3Client::FetchMessage 方法"
linktitle: "FetchMessage"
articleTitle: "FetchMessage"
second_title: "Aspose.Email for C++"
description: "获取消息"
type: docs
weight: 400
url: /zh/cpp/aspose.email.clients.pop3/pop3client/fetchmessage/
---

## FetchMessage (1 of 4) {#fetchmessage_1}

获取消息

**Returns:** MailMessage that represents e-mail message

```cpp
FetchMessage(int32_t sequenceNumber)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |

---

## FetchMessage (2 of 4) {#fetchmessage_2}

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

## FetchMessage (3 of 4) {#fetchmessage_3}

获取消息

**Returns:** MailMessage that represents e-mail message

```cpp
FetchMessage(System::SharedPtr < IConnection > connection, System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |

---

## FetchMessage (4 of 4) {#fetchmessage_4}

获取消息

**Returns:** MailMessage that represents e-mail message

```cpp
FetchMessage(System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |

