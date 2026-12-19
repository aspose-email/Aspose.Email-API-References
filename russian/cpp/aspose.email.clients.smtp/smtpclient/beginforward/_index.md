---
title: "Aspose::Email::Clients::Smtp::SmtpClient::BeginForward метод"
linktitle: "BeginForward"
articleTitle: "BeginForward"
second_title: "Aspose.Email for C++"
description: "Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5."
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.smtp/smtpclient/beginforward/
---

## BeginForward (1 of 13) {#beginforward_1}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::SharedPtr < IConnection > connection, System::String sender, System::SharedPtr < MailAddressCollection > recipients, System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| отправитель | Отправитель пересылаемого сообщения. |
| получатели | Получатели пересланного сообщения. |
| сообщение | Сообщение для пересылки. |

---

## BeginForward (2 of 13) {#beginforward_2}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::SharedPtr < IConnection > connection, System::String sender, System::SharedPtr < MailAddressCollection > recipients, System::SharedPtr < MailMessage > message, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| отправитель | Отправитель пересылаемого сообщения. |
| получатели | Получатели пересланного сообщения. |
| сообщение | Сообщение для пересылки. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginForward (3 of 13) {#beginforward_3}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::SharedPtr < IConnection > connection, System::String sender, System::SharedPtr < MailAddressCollection > recipients, System::SharedPtr < MailMessage > message, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| отправитель | Отправитель пересылаемого сообщения. |
| получатели | Получатели пересланного сообщения. |
| сообщение | Сообщение для пересылки. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginForward (4 of 13) {#beginforward_4}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::SharedPtr < IConnection > connection, System::String sender, System::SharedPtr < MailAddressCollection > recipients, System::SharedPtr < System::IO::Stream > messageStream, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| отправитель | Отправитель пересылаемого сообщения. |
| получатели | Получатели пересланного сообщения. |
| messageStream | Поток, представляющий сообщение в формате eml. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginForward (5 of 13) {#beginforward_5}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::SharedPtr < IConnection > connection, System::String sender, System::String recipient, System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| отправитель | Отправитель пересылаемого сообщения. |
| получатель | Получатель пересланного сообщения. |
| сообщение | Сообщение для пересылки. |

---

## BeginForward (6 of 13) {#beginforward_6}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::SharedPtr < IConnection > connection, System::String sender, System::String recipient, System::SharedPtr < MailMessage > message, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| отправитель | Отправитель пересылаемого сообщения. |
| получатель | Получатели пересланного сообщения. |
| сообщение | Сообщение для пересылки. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginForward (7 of 13) {#beginforward_7}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::SharedPtr < IConnection > connection, System::String sender, System::String recipient, System::SharedPtr < MailMessage > message, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| отправитель | Отправитель пересылаемого сообщения. |
| получатель | Получатели пересланного сообщения. |
| сообщение | Сообщение для пересылки. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginForward (8 of 13) {#beginforward_8}

Запускает асинхронную пересылку электронной почты.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::String sender, System::SharedPtr < MailAddressCollection > recipients, System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| отправитель | Отправитель пересылаемого сообщения. |
| получатели | Получатели пересланного сообщения. |
| сообщение | Сообщение для пересылки. |

---

## BeginForward (9 of 13) {#beginforward_9}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::String sender, System::SharedPtr < MailAddressCollection > recipients, System::SharedPtr < MailMessage > message, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| отправитель | Отправитель пересылаемого сообщения. |
| получатели | Получатели пересланного сообщения. |
| сообщение | Сообщение для пересылки. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginForward (10 of 13) {#beginforward_10}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::String sender, System::SharedPtr < MailAddressCollection > recipients, System::SharedPtr < MailMessage > message, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| отправитель | Отправитель пересылаемого сообщения. |
| получатели | Получатели пересланного сообщения. |
| сообщение | Сообщение для пересылки. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginForward (11 of 13) {#beginforward_11}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::String sender, System::String recipient, System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| отправитель | Отправитель пересылаемого сообщения. |
| получатель | Получатели пересланного сообщения. |
| сообщение | Сообщение для пересылки. |

---

## BeginForward (12 of 13) {#beginforward_12}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::String sender, System::String recipient, System::SharedPtr < MailMessage > message, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| отправитель | Отправитель пересылаемого сообщения. |
| получатель | Получатели пересланного сообщения. |
| сообщение | Сообщение для пересылки. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginForward (13 of 13) {#beginforward_13}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginForward(System::String sender, System::String recipient, System::SharedPtr < MailMessage > message, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| отправитель | Отправитель пересылаемого сообщения. |
| получатель | Получатели пересланного сообщения. |
| сообщение | Сообщение для пересылки. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

