---
title: "Aspose::Email::Clients::Imap::ImapClient::UnselectFolder 方法"
linktitle: "UnselectFolder"
articleTitle: "UnselectFolder"
second_title: "Aspose.Email for C++"
description: "永久删除当前选定文件夹中标记为已删除的所有消息，并移除该文件夹的已选状态。"
type: docs
weight: 2100
url: /zh/cpp/aspose.email.clients.imap/imapclient/unselectfolder/
---

## UnselectFolder (1 of 4) {#unselectfolder_1}

永久删除当前选定文件夹中标记为已删除的所有消息，并移除该文件夹的已选状态。

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
UnselectFolder()
```

---

## UnselectFolder (2 of 4) {#unselectfolder_2}

取消选择当前已选择的文件夹。如果 doNotExpunge 属性为 true，则所有标记为已删除的邮件将被移除；否则删除操作被取消。请注意，此操作仅在服务器支持 RFC3691 时有效。查看更多 https://tools.ietf.org/html/rfc3691

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
UnselectFolder(bool doNotExpunge)
```

| 参数 | 描述 |
| --- | --- |
| doNotExpunge | 指定是否应移除标记为已删除的邮件。 |

---

## UnselectFolder (3 of 4) {#unselectfolder_3}

永久删除当前选定文件夹中标记为已删除的所有消息，并移除该文件夹的已选状态。

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
UnselectFolder(System::SharedPtr < IConnection > connection)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |

---

## UnselectFolder (4 of 4) {#unselectfolder_4}

取消选择当前已选择的文件夹。如果 doNotExpunge 属性为 true，则所有标记为已删除的邮件将被移除；否则删除操作被取消。请注意，此操作仅在服务器支持 RFC3691 时有效。查看更多 https://tools.ietf.org/html/rfc3691

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
UnselectFolder(System::SharedPtr < IConnection > connection, bool doNotExpunge)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| doNotExpunge | 指定是否应移除标记为已删除的邮件。 |

