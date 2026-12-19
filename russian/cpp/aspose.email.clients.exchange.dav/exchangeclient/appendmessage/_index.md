---
title: "Aspose::Email::Clients::Exchange::Dav::ExchangeClient::AppendMessage метод"
linktitle: "AppendMessage"
articleTitle: "AppendMessage"
second_title: "Aspose.Email for C++"
description: "Загружает почтовое сообщение в указанную папку"
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.exchange.dav/exchangeclient/appendmessage/
---

## AppendMessage (1 of 2) {#appendmessage_1}

Загружает почтовое сообщение в указанную папку

**Returns:** An uri of created message

```cpp
AppendMessage(System::String folder, System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка, в которую загружается сообщение |
| сообщение | Сообщение для загрузки |

---

## AppendMessage (2 of 2) {#appendmessage_2}

Загружает почтовое сообщение в указанную папку

**Returns:** An uri of created message

```cpp
AppendMessage(System::String folder, System::SharedPtr < MailMessage > message, bool markAsSent)
```

| Параметр | Описание |
| --- | --- |
| папка | URI папки, в которую загружается сообщение |
| сообщение | Сообщение для загрузки |
| markAsSent | Значение, указывающее, следует ли добавить сообщение как отправленное или как черновик. |

