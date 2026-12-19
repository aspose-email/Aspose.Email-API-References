---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginAppendMessage метод"
linktitle: "BeginAppendMessage"
articleTitle: "BeginAppendMessage"
second_title: "Aspose.Email for C++"
description: "Начинает добавлять сообщение в конец указанной папки. Если текущая папка не указана, используется папка по умолчанию."
type: docs
weight: 60
url: /ru/cpp/aspose.email.clients.imap/imapclient/beginappendmessage/
---

## BeginAppendMessage (1 of 16) {#beginappendmessage_1}

Начинает добавлять сообщение в конец указанной папки. Если текущая папка не указана, используется папка по умолчанию.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::SharedPtr < IConnection > connection, System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| сообщение | Почтовое сообщение для загрузки |

---

## BeginAppendMessage (2 of 16) {#beginappendmessage_2}

Начинает добавление сообщения в конец текущей папки. Если текущая папка не указана, используется папка по умолчанию.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::SharedPtr < IConnection > connection, System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| fileName | Имя файла (*.eml) почтового сообщения, которое будет загружено |

---

## BeginAppendMessage (3 of 16) {#beginappendmessage_3}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка, которая получит почтовое сообщение |
| сообщение | Почтовое сообщение для загрузки |

---

## BeginAppendMessage (4 of 16) {#beginappendmessage_4}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < MailMessage > message, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка, которая получит почтовое сообщение |
| сообщение | Почтовое сообщение для загрузки |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAppendMessage (5 of 16) {#beginappendmessage_5}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < MailMessage > message, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка, которая получит почтовое сообщение |
| сообщение | Почтовое сообщение для загрузки |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginAppendMessage (6 of 16) {#beginappendmessage_6}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::SharedPtr < IConnection > connection, System::String folderName, System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка, которая получит почтовое сообщение |
| fileName | Имя файла (*.eml) почтового сообщения, которое будет загружено |

---

## BeginAppendMessage (7 of 16) {#beginappendmessage_7}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::SharedPtr < IConnection > connection, System::String folderName, System::String fileName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка, которая получит почтовое сообщение |
| fileName | Имя файла (*.eml) почтового сообщения, которое будет загружено |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAppendMessage (8 of 16) {#beginappendmessage_8}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::SharedPtr < IConnection > connection, System::String folderName, System::String fileName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка, которая получит почтовое сообщение |
| fileName | Имя файла (*.eml) почтового сообщения, которое будет загружено |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginAppendMessage (9 of 16) {#beginappendmessage_9}

Начинает добавлять сообщение в конец указанной папки. Если текущая папка не указана, используется папка по умолчанию.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| сообщение | Почтовое сообщение для загрузки |

---

## BeginAppendMessage (10 of 16) {#beginappendmessage_10}

Начинает добавление сообщения в конец текущей папки. Если текущая папка не указана, используется папка по умолчанию.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| fileName | Имя файла (*.eml) почтового сообщения, которое будет загружено |

---

## BeginAppendMessage (11 of 16) {#beginappendmessage_11}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::String folderName, System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка, которая получит почтовое сообщение |
| сообщение | Почтовое сообщение для загрузки |

---

## BeginAppendMessage (12 of 16) {#beginappendmessage_12}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::String folderName, System::SharedPtr < MailMessage > message, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка, которая получит почтовое сообщение |
| сообщение | Почтовое сообщение для загрузки |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAppendMessage (13 of 16) {#beginappendmessage_13}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::String folderName, System::SharedPtr < MailMessage > message, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка, которая получит почтовое сообщение |
| сообщение | Почтовое сообщение для загрузки |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginAppendMessage (14 of 16) {#beginappendmessage_14}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::String folderName, System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка, которая получит почтовое сообщение |
| fileName | Имя файла (*.eml) почтового сообщения, которое будет загружено |

---

## BeginAppendMessage (15 of 16) {#beginappendmessage_15}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::String folderName, System::String fileName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка, которая получит почтовое сообщение |
| fileName | Имя файла (*.eml) почтового сообщения, которое будет загружено |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAppendMessage (16 of 16) {#beginappendmessage_16}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessage(System::String folderName, System::String fileName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка, которая получит почтовое сообщение |
| fileName | Имя файла (*.eml) почтового сообщения, которое будет загружено |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

