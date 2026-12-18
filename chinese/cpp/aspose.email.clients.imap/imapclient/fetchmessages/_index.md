---
title: "Aspose::Email::Clients::Imap::ImapClient::FetchMessages 方法"
linktitle: "FetchMessages"
articleTitle: "FetchMessages"
second_title: "Aspose.Email for C++"
description: "获取消息"
type: docs
weight: 1130
url: /zh/cpp/aspose.email.clients.imap/imapclient/fetchmessages/
---

## FetchMessages (1 of 4) {#fetchmessages_1}

获取消息

**Returns:** List of MailMessage objects

```cpp
FetchMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumbers)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumbers | 消息的序列号 |

---

## FetchMessages (2 of 4) {#fetchmessages_2}

获取消息

**Returns:** List of MailMessage objects

```cpp
FetchMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uids)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uids | 消息的序列号 |

---

## FetchMessages (3 of 4) {#fetchmessages_3}

获取消息

**Returns:** List of MailMessage objects

```cpp
FetchMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumbers)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumbers | 消息的序列号 |

---

## FetchMessages (4 of 4) {#fetchmessages_4}

获取消息

**Returns:** List of MailMessage objects

```cpp
FetchMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uids)
```

| 参数 | 描述 |
| --- | --- |
| uids | 消息的序列号 |

