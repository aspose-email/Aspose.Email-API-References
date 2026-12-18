---
title: "Aspose::Email::Clients::Imap::ImapClient::AppendMessages 方法"
linktitle: "AppendMessages"
articleTitle: "AppendMessages"
second_title: "Aspose.Email for C++"
description: "将邮件消息上传到当前文件夹；如果未指定当前文件夹，则使用默认文件夹。"
type: docs
weight: 30
url: /zh/cpp/aspose.email.clients.imap/imapclient/appendmessages/
---

## AppendMessages (1 of 4) {#appendmessages_1}

将邮件消息上传到当前文件夹；如果未指定当前文件夹，则使用默认文件夹。

**Returns:** An unique id of appended message

```cpp
AppendMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 消息 | 待上传的电子邮件消息的枚举 |

---

## AppendMessages (2 of 4) {#appendmessages_2}

将邮件上传到指定的文件夹

**Returns:** An unique id of appended message

```cpp
AppendMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 将接收邮件的文件夹 |
| 消息 | 待上传的电子邮件消息的枚举 |

---

## AppendMessages (3 of 4) {#appendmessages_3}

将邮件消息上传到当前文件夹；如果未指定当前文件夹，则使用默认文件夹。

**Returns:** An unique id of appended message

```cpp
AppendMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 待上传的电子邮件消息的枚举 |

---

## AppendMessages (4 of 4) {#appendmessages_4}

将邮件上传到指定的文件夹

**Returns:** An unique id of appended message

```cpp
AppendMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 将接收邮件的文件夹 |
| 消息 | 待上传的电子邮件消息的枚举 |

