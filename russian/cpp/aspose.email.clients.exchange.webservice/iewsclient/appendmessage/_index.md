---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::AppendMessage метод"
linktitle: "AppendMessage"
articleTitle: "AppendMessage"
second_title: "Aspose.Email for C++"
description: "Загружает сообщение почты в папку Inbox."
type: docs
weight: 30
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/appendmessage/
---

## AppendMessage (1 of 5) {#appendmessage_1}

Загружает сообщение почты в папку Inbox.

**Returns:** An uri of created message

```cpp
AppendMessage(System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| сообщение | Сообщение для загрузки |

---

## AppendMessage (2 of 5) {#appendmessage_2}

Загружает почтовое сообщение в указанную папку

**Returns:** An uri of created message

```cpp
AppendMessage(System::SharedPtr < Mapi::MapiMessage > mapiMessage)
```

| Параметр | Описание |
| --- | --- |
| mapiMessage | Сообщение для загрузки |

---

## AppendMessage (3 of 5) {#appendmessage_3}

Загружает почтовое сообщение в указанную папку

**Returns:** An uri of created message

```cpp
AppendMessage(System::SharedPtr < Mapi::MapiMessage > mapiMessage, bool markAsSent)
```

| Параметр | Описание |
| --- | --- |
| mapiMessage | Сообщение для загрузки |
| markAsSent | Значение, указывающее, следует ли добавить сообщение как отправленное или как черновик. |

---

## AppendMessage (4 of 5) {#appendmessage_4}

Загружает почтовое сообщение в указанную папку

**Returns:** An uri of created message

```cpp
AppendMessage(System::String folderUri, System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| folderUri | URI папки, в которую загружается сообщение. |
| сообщение | Сообщение для загрузки |

---

## AppendMessage (5 of 5) {#appendmessage_5}

Загружает почтовое сообщение в указанную папку

**Returns:** An uri of created message

```cpp
AppendMessage(System::String folderUri, System::SharedPtr < Mapi::MapiMessage > mapiMessage, bool markAsSent)
```

| Параметр | Описание |
| --- | --- |
| folderUri | URI папки, в которую загружается сообщение. |
| mapiMessage | Сообщение для загрузки |
| markAsSent | Значение, указывающее, следует ли добавить сообщение как отправленное или как черновик. |

