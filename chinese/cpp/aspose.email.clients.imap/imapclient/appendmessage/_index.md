---
title: "Aspose::Email::Clients::Imap::ImapClient::AppendMessage 方法"
linktitle: "AppendMessage"
articleTitle: "AppendMessage"
second_title: "Aspose.Email for C++"
description: "将邮件消息上传到当前文件夹；如果未指定当前文件夹，则使用默认文件夹。"
type: docs
weight: 20
url: /zh/cpp/aspose.email.clients.imap/imapclient/appendmessage/
---

## AppendMessage (1 of 8) {#appendmessage_1}

将邮件消息上传到当前文件夹；如果未指定当前文件夹，则使用默认文件夹。

**Returns:** An unique id of appended message

```cpp
AppendMessage(System::SharedPtr < IConnection > connection, System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 消息 | 要上传的邮件 |

---

## AppendMessage (2 of 8) {#appendmessage_2}

将邮件消息上传到当前文件夹；如果未指定当前文件夹，则使用默认文件夹。

**Returns:** An unique id of appended message

```cpp
AppendMessage(System::SharedPtr < IConnection > connection, System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| fileName | 将要上传的邮件的文件名 (*.eml) |

---

## AppendMessage (3 of 8) {#appendmessage_3}

将邮件上传到指定的文件夹

**Returns:** An unique id of appended message

```cpp
AppendMessage(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 将接收邮件的文件夹 |
| 消息 | 要上传的邮件 |

---

## AppendMessage (4 of 8) {#appendmessage_4}

将邮件上传到指定的文件夹

**Returns:** An unique id of appended message

```cpp
AppendMessage(System::SharedPtr < IConnection > connection, System::String folderName, System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 将接收邮件的文件夹 |
| fileName | 将要上传的邮件的文件名 (*.eml) |

---

## AppendMessage (5 of 8) {#appendmessage_5}

将邮件消息上传到当前文件夹；如果未指定当前文件夹，则使用默认文件夹。

**Returns:** An unique id of appended message

```cpp
AppendMessage(System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 要上传的邮件 |

---

## AppendMessage (6 of 8) {#appendmessage_6}

将邮件消息上传到当前文件夹；如果未指定当前文件夹，则使用默认文件夹。

**Returns:** An unique id of appended message

```cpp
AppendMessage(System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| fileName | 将要上传的邮件的文件名 (*.eml) |

---

## AppendMessage (7 of 8) {#appendmessage_7}

将邮件上传到指定的文件夹

**Returns:** An unique id of appended message

```cpp
AppendMessage(System::String folderName, System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 将接收邮件的文件夹 |
| 消息 | 要上传的邮件 |

---

## AppendMessage (8 of 8) {#appendmessage_8}

将邮件上传到指定的文件夹

**Returns:** An unique id of appended message

```cpp
AppendMessage(System::String folderName, System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 将接收邮件的文件夹 |
| fileName | 将要上传的邮件的文件名 (*.eml) |

