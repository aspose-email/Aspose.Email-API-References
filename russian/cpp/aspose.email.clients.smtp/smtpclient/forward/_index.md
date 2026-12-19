---
title: "Aspose::Email::Clients::Smtp::SmtpClient::Forward метод"
linktitle: "Forward"
articleTitle: "Forward"
second_title: "Aspose.Email for C++"
description: "Пересылает указанное сообщение получателю"
type: docs
weight: 110
url: /ru/cpp/aspose.email.clients.smtp/smtpclient/forward/
---

## Forward (1 of 6) {#forward_1}

Пересылает указанное сообщение получателю

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Forward(System::SharedPtr < IConnection > connection, System::String sender, System::SharedPtr < MailAddressCollection > recipients, System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| отправитель | Отправитель пересылаемого сообщения. |
| получатели | Получатели пересланного сообщения. |
| сообщение | Сообщение для пересылки. |

---

## Forward (2 of 6) {#forward_2}

Пересылает указанное сообщение получателю

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Forward(System::SharedPtr < IConnection > connection, System::String sender, System::SharedPtr < MailAddressCollection > recipients, System::SharedPtr < System::IO::Stream > messageStream)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| отправитель | Отправитель пересылаемого сообщения. |
| получатели | Получатели пересланного сообщения. |
| messageStream | Поток, представляющий сообщение в формате eml. |

---

## Forward (3 of 6) {#forward_3}

Пересылает указанное сообщение получателю

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Forward(System::SharedPtr < IConnection > connection, System::String sender, System::String recipient, System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| отправитель | Отправитель пересылаемого сообщения. |
| получатель | Получатель пересланного сообщения. |
| сообщение | Сообщение для пересылки. |

---

## Forward (4 of 6) {#forward_4}

Пересылает указанное сообщение получателю

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Forward(System::String sender, System::SharedPtr < MailAddressCollection > recipients, System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| отправитель | Отправитель пересылаемого сообщения. |
| получатели | Получатели пересланного сообщения. |
| сообщение | Сообщение для пересылки. |

---

## Forward (5 of 6) {#forward_5}

Пересылает указанное сообщение получателю

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Forward(System::String sender, System::SharedPtr < MailAddressCollection > recipients, System::SharedPtr < System::IO::Stream > messageStream)
```

| Параметр | Описание |
| --- | --- |
| отправитель | Отправитель пересылаемого сообщения. |
| получатели | Получатели пересланного сообщения. |
| messageStream | Поток, представляющий сообщение в формате eml. |

---

## Forward (6 of 6) {#forward_6}

Пересылает указанное сообщение получателю

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Forward(System::String sender, System::String recipient, System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| отправитель | Отправитель пересылаемого сообщения. |
| получатель | Получатель пересланного сообщения. |
| сообщение | Сообщение для пересылки. |

