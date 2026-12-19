---
title: "Aspose::Email::Clients::Google::IGmailClient::AppendMessage метод"
linktitle: "AppendMessage"
articleTitle: "AppendMessage"
second_title: "Aspose.Email for C++"
description: "Непосредственно добавляет сообщение в INBOX, аналогично IMAP APPEND, обходя большинство сканирования и классификации."
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.google/igmailclient/appendmessage/
---

## AppendMessage (1 of 2) {#appendmessage_1}

Непосредственно добавляет сообщение в INBOX, аналогично IMAP APPEND, обходя большинство сканирования и классификации. Не отправляет сообщение.

**Returns:** The Id of appended message.

```cpp
AppendMessage(System::SharedPtr < MailMessage > msg)
```

| Параметр | Описание |
| --- | --- |
| msg | MailMerssage, который будет добавлен. |

---

## AppendMessage (2 of 2) {#appendmessage_2}

Непосредственно добавляет сообщение только в почтовый ящик этого пользователя, аналогично IMAP APPEND, обходя большинство сканирования и классификации. Не отправляет сообщение.

**Returns:** The Id of appended message.

```cpp
AppendMessage(System::SharedPtr < MailMessage > msg, System::String labelName)
```

| Параметр | Описание |
| --- | --- |
| msg | MailMerssage, который будет добавлен. |
| labelName | Имя метки, которое будет применено к добавленному сообщению. Если имя равно null или пусто, будет применена метка INBOX. |

