---
title: "Aspose::Email::Clients::Graph::IGraphClient::Send метод"
linktitle: "Отправить"
articleTitle: "Отправить"
second_title: "Aspose.Email for C++"
description: "Отправляет электронное сообщение"
type: docs
weight: 530
url: /ru/cpp/aspose.email.clients.graph/igraphclient/send/
---

## Send (1 of 4) {#send_1}

Отправляет электронное сообщение

**Returns:** virtual void Aspose::Email::Clients::Graph::

```cpp
Send(System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| сообщение | MailMessage Aspose::Email::MailMessage для отправки |

---

## Send (2 of 4) {#send_2}

Отправляет электронное сообщение

**Returns:** virtual void Aspose::Email::Clients::Graph::

```cpp
Send(System::SharedPtr < Mapi::MapiMessage > message)
```

| Параметр | Описание |
| --- | --- |
| сообщение | Сообщение Mapi для отправки |

---

## Send (3 of 4) {#send_3}

Отправляет электронное сообщение

**Returns:** virtual void Aspose::Email::Clients::Graph::

```cpp
Send(System::SharedPtr < Mapi::MapiMessage > message, bool saveToSentItems)
```

| Параметр | Описание |
| --- | --- |
| сообщение | Сообщение Mapi для отправки |
| saveToSentItems | Указывает, следует ли сохранять сообщение в папке Отправленные. |

---

## Send (4 of 4) {#send_4}

Отправить сообщение в папке черновиков. Черновик сообщения может быть новым черновиком сообщения, черновиком ответа, черновиком ответа всем или черновиком пересылки. Затем сообщение сохраняется в папке Отправленные.

**Returns:** virtual void Aspose::Email::Clients::Graph::

```cpp
Send(System::String itemId)
```

| Параметр | Описание |
| --- | --- |
| itemId | Идентификатор элемента черновика сообщения |

