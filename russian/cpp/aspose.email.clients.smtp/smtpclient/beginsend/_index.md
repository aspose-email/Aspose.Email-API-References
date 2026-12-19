---
title: "Aspose::Email::Clients::Smtp::SmtpClient::BeginSend метод"
linktitle: "BeginSend"
articleTitle: "BeginSend"
second_title: "Aspose.Email for C++"
description: "Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5."
type: docs
weight: 30
url: /ru/cpp/aspose.email.clients.smtp/smtpclient/beginsend/
---

## BeginSend (1 of 26) {#beginsend_1}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(const System::ArrayPtr< System::SharedPtr < MailMessage >> & messages)
```

| Параметр | Описание |
| --- | --- |
| сообщения | Массив MailMessage, представляющий сообщения электронной почты для отправки. |

---

## BeginSend (2 of 26) {#beginsend_2}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, const System::ArrayPtr< System::SharedPtr < MailMessage >> & messages)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| сообщения | Массив MailMessage, представляющий сообщения электронной почты для отправки. |

---

## BeginSend (3 of 26) {#beginsend_3}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| сообщение | Представляет сообщение электронной почты |

---

## BeginSend (4 of 26) {#beginsend_4}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::SharedPtr < MailMessage > message, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| сообщение | Представляет сообщение электронной почты |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSend (5 of 26) {#beginsend_5}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::SharedPtr < MailMessage > message, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| сообщение | Представляет сообщение электронной почты |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginSend (6 of 26) {#beginsend_6}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| сообщения | Массив MailMessage, представляющий сообщения электронной почты для отправки. |

---

## BeginSend (7 of 26) {#beginsend_7}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| сообщения | Массив MailMessage, представляющий сообщения электронной почты для отправки. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSend (8 of 26) {#beginsend_8}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| сообщения | Массив MailMessage, представляющий сообщения электронной почты для отправки. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginSend (9 of 26) {#beginsend_9}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::EventHandler< System::SharedPtr < MailMessageEventArgs >> messageSentDelegate)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| сообщения | Массив MailMessage, представляющий сообщения электронной почты для отправки. |
| messageSentDelegate | Ссылается на метод, который будет вызван после отправки сообщения. |

---

## BeginSend (10 of 26) {#beginsend_10}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::EventHandler< System::SharedPtr < MailMessageEventArgs >> messageSentDelegate, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| сообщения | Массив MailMessage, представляющий сообщения электронной почты для отправки. |
| messageSentDelegate | Ссылается на метод, который будет вызван после отправки сообщения. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSend (11 of 26) {#beginsend_11}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::EventHandler< System::SharedPtr < MailMessageEventArgs >> messageSentDelegate, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| сообщения | Массив MailMessage, представляющий сообщения электронной почты для отправки. |
| messageSentDelegate | Ссылается на метод, который будет вызван после отправки сообщения. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginSend (12 of 26) {#beginsend_12}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::String from, System::String recipients, System::String subject, System::String body)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| от | Строка, содержащая адрес отправителя сообщения. |
| получатели | Строка, содержащая адрес получателей. |
| тема | Тема сообщения. |
| тело | Тело сообщения. |

---

## BeginSend (13 of 26) {#beginsend_13}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::String from, System::String recipients, System::String subject, System::String body, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| от | Строка, содержащая адрес отправителя сообщения. |
| получатели | Строка, содержащая адрес получателей. |
| тема | Тема сообщения. |
| тело | Тело сообщения. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSend (14 of 26) {#beginsend_14}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < IConnection > connection, System::String from, System::String recipients, System::String subject, System::String body, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| от | Строка, содержащая адрес отправителя сообщения. |
| получатели | Строка, содержащая адрес получателей. |
| тема | Тема сообщения. |
| тело | Тело сообщения. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginSend (15 of 26) {#beginsend_15}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| сообщение | Представляет сообщение электронной почты |

---

## BeginSend (16 of 26) {#beginsend_16}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < MailMessage > message, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| сообщение | Представляет сообщение электронной почты |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSend (17 of 26) {#beginsend_17}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < MailMessage > message, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| сообщение | Представляет сообщение электронной почты |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginSend (18 of 26) {#beginsend_18}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| Параметр | Описание |
| --- | --- |
| сообщения | Массив MailMessage, представляющий сообщения электронной почты для отправки. |

---

## BeginSend (19 of 26) {#beginsend_19}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| сообщения | Массив MailMessage, представляющий сообщения электронной почты для отправки. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSend (20 of 26) {#beginsend_20}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| сообщения | Массив MailMessage, представляющий сообщения электронной почты для отправки. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginSend (21 of 26) {#beginsend_21}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::EventHandler< System::SharedPtr < MailMessageEventArgs >> messageSentDelegate)
```

| Параметр | Описание |
| --- | --- |
| сообщения | Массив MailMessage, представляющий сообщения электронной почты для отправки. |
| messageSentDelegate | Ссылается на метод, который будет вызван после отправки сообщения. |

---

## BeginSend (22 of 26) {#beginsend_22}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::EventHandler< System::SharedPtr < MailMessageEventArgs >> messageSentDelegate, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| сообщения | Массив MailMessage, представляющий сообщения электронной почты для отправки. |
| messageSentDelegate | Ссылается на метод, который будет вызван после отправки сообщения. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSend (23 of 26) {#beginsend_23}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::EventHandler< System::SharedPtr < MailMessageEventArgs >> messageSentDelegate, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| сообщения | Массив MailMessage, представляющий сообщения электронной почты для отправки. |
| messageSentDelegate | Ссылается на метод, который будет вызван после отправки сообщения. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginSend (24 of 26) {#beginsend_24}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::String from, System::String recipients, System::String subject, System::String body)
```

| Параметр | Описание |
| --- | --- |
| от | Строка, содержащая адрес отправителя сообщения. |
| получатели | Строка, содержащая адрес получателей. |
| тема | Тема сообщения. |
| тело | Тело сообщения. |

---

## BeginSend (25 of 26) {#beginsend_25}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::String from, System::String recipients, System::String subject, System::String body, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| от | Строка, содержащая адрес отправителя сообщения. |
| получатели | Строка, содержащая адрес получателей. |
| тема | Тема сообщения. |
| тело | Тело сообщения. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSend (26 of 26) {#beginsend_26}

Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSend(System::String from, System::String recipients, System::String subject, System::String body, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| от | Строка, содержащая адрес отправителя сообщения. |
| получатели | Строка, содержащая адрес получателей. |
| тема | Тема сообщения. |
| тело | Тело сообщения. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

