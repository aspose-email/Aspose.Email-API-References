---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::Send метод"
linktitle: "Отправить"
articleTitle: "Отправить"
second_title: "Aspose.Email for C++"
description: "Отправляет указанное сообщение."
type: docs
weight: 1270
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/send/
---

## Send (1 of 3) {#send_1}

Отправляет указанное сообщение.

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
Send(System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| сообщение | Сообщение. |

---

## Send (2 of 3) {#send_2}

Отправляет сообщение.

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
Send(System::SharedPtr < MailMessage > message, System::SharedPtr < Mapi::FollowUpOptions > messageOptions)
```

| Параметр | Описание |
| --- | --- |
| сообщение | Объект MailMessage для отправки. |
| messageOptions | Объект FollowUpOptions, представляющий дополнительные параметры для использования флагов последующего действия и кнопок голосования. |

---

## Send (3 of 3) {#send_3}

Отправляет указанное сообщение

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
Send(System::String from, System::String to, System::String subject, System::String body)
```

| Параметр | Описание |
| --- | --- |
| от | Адрес отправителя |
| к | Адрес получателя |
| тема | Тема сообщения |
| тело | Текст сообщения |

