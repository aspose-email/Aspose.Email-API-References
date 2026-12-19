---
title: "Aspose::Email::Clients::Smtp::SmtpClient::Send метод"
linktitle: "Отправить"
articleTitle: "Отправить"
second_title: "Aspose.Email for C++"
description: "Отправить указанное сообщение."
type: docs
weight: 230
url: /ru/cpp/aspose.email.clients.smtp/smtpclient/send/
---

## Send (1 of 10) {#send_1}

Отправить указанное сообщение.

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Send(const System::ArrayPtr< System::SharedPtr < MailMessage >> & messages)
```

| Параметр | Описание |
| --- | --- |
| сообщения | Массив MailMessage, представляющий сообщения электронной почты для отправки. |

---

## Send (2 of 10) {#send_2}

Отправить указанное сообщение.

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Send(System::SharedPtr < IConnection > connection, const System::ArrayPtr< System::SharedPtr < MailMessage >> & messages)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| сообщения | Массив MailMessage, представляющий сообщения электронной почты для отправки. |

---

## Send (3 of 10) {#send_3}

Отправить указанное сообщение.

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Send(System::SharedPtr < IConnection > connection, System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| сообщение | MailMessage, представляющий электронное сообщение. |

---

## Send (4 of 10) {#send_4}

Отправьте указанную коллекцию сообщений.

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Send(System::SharedPtr < IConnection > connection, System::SharedPtr < MailMessageCollection > messages)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| сообщения | Коллекция сообщений. |

---

## Send (5 of 10) {#send_5}

Отправьте указанные сообщения.

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Send(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| сообщения | IEnumerator, поддерживающий итерацию сообщений. |

---

## Send (6 of 10) {#send_6}

Создаёт и отправляет указанное сообщение.

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Send(System::SharedPtr < IConnection > connection, System::String from, System::String recipients, System::String subject, System::String body)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| от | Строка, содержащая адрес отправителя сообщения. |
| получатели | Строка, содержащая адрес получателей. |
| тема | Тема сообщения. |
| тело | Тело сообщения. |

---

## Send (7 of 10) {#send_7}

Отправить указанное сообщение.

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Send(System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| сообщение | MailMessage, представляющий электронное сообщение. |

---

## Send (8 of 10) {#send_8}

Отправьте указанную коллекцию сообщений.

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Send(System::SharedPtr < MailMessageCollection > messages)
```

| Параметр | Описание |
| --- | --- |
| сообщения | Коллекция сообщений. |

---

## Send (9 of 10) {#send_9}

Отправьте указанные сообщения.

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Send(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| Параметр | Описание |
| --- | --- |
| сообщения | IEnumerator, поддерживающий итерацию сообщений. |

---

## Send (10 of 10) {#send_10}

Создаёт и отправляет указанное сообщение.

**Returns:** void Aspose::Email::Clients::Smtp::

```cpp
Send(System::String from, System::String recipients, System::String subject, System::String body)
```

| Параметр | Описание |
| --- | --- |
| от | Строка, содержащая адрес отправителя сообщения. |
| получатели | Строка, содержащая адрес получателей. |
| тема | Тема сообщения. |
| тело | Тело сообщения. |

