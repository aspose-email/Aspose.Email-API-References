---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginAppendMessages метод"
linktitle: "BeginAppendMessages"
articleTitle: "BeginAppendMessages"
second_title: "Aspose.Email for C++"
description: "Начинает добавлять сообщение в конец указанной папки. Если текущая папка не указана, используется папка по умолчанию."
type: docs
weight: 70
url: /ru/cpp/aspose.email.clients.imap/imapclient/beginappendmessages/
---

## BeginAppendMessages (1 of 16) {#beginappendmessages_1}

Начинает добавлять сообщение в конец указанной папки. Если текущая папка не указана, используется папка по умолчанию.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| сообщения | Перечисление электронных сообщений для загрузки |

---

## BeginAppendMessages (2 of 16) {#beginappendmessages_2}

Начинает добавление сообщения в конец текущей папки. Если текущая папка не указана, используется папка по умолчанию.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> fileNames)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| fileNames | Имена файлов (*.eml) электронных сообщений, которые будут загружены |

---

## BeginAppendMessages (3 of 16) {#beginappendmessages_3}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка, которая получит почтовое сообщение |
| сообщения | Перечисление электронных сообщений для загрузки |

---

## BeginAppendMessages (4 of 16) {#beginappendmessages_4}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка, которая получит почтовое сообщение |
| сообщения | Перечисление электронных сообщений для загрузки |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAppendMessages (5 of 16) {#beginappendmessages_5}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка, которая получит почтовое сообщение |
| сообщения | Перечисление электронных сообщений для загрузки |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginAppendMessages (6 of 16) {#beginappendmessages_6}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> fileNames)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка, которая получит почтовое сообщение |
| fileNames | Имена файлов (*.eml) электронных сообщений, которые будут загружены |

---

## BeginAppendMessages (7 of 16) {#beginappendmessages_7}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> fileNames, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка, которая получит почтовое сообщение |
| fileNames | Имена файлов (*.eml) электронных сообщений, которые будут загружены |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAppendMessages (8 of 16) {#beginappendmessages_8}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> fileNames, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка, которая получит почтовое сообщение |
| fileNames | Имена файлов (*.eml) электронных сообщений, которые будут загружены |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginAppendMessages (9 of 16) {#beginappendmessages_9}

Начинает добавлять сообщение в конец указанной папки. Если текущая папка не указана, используется папка по умолчанию.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| Параметр | Описание |
| --- | --- |
| сообщения | Перечисление электронных сообщений для загрузки |

---

## BeginAppendMessages (10 of 16) {#beginappendmessages_10}

Начинает добавление сообщения в конец текущей папки. Если текущая папка не указана, используется папка по умолчанию.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> fileNames)
```

| Параметр | Описание |
| --- | --- |
| fileNames | Имена файлов (*.eml) электронных сообщений, которые будут загружены |

---

## BeginAppendMessages (11 of 16) {#beginappendmessages_11}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка, которая получит почтовое сообщение |
| сообщения | Перечисление электронных сообщений для загрузки |

---

## BeginAppendMessages (12 of 16) {#beginappendmessages_12}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка, которая получит почтовое сообщение |
| сообщения | Перечисление электронных сообщений для загрузки |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAppendMessages (13 of 16) {#beginappendmessages_13}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка, которая получит почтовое сообщение |
| сообщения | Перечисление электронных сообщений для загрузки |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginAppendMessages (14 of 16) {#beginappendmessages_14}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> fileNames)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка, которая получит почтовое сообщение |
| fileNames | Имена файлов (*.eml) электронных сообщений, которые будут загружены |

---

## BeginAppendMessages (15 of 16) {#beginappendmessages_15}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> fileNames, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка, которая получит почтовое сообщение |
| fileNames | Имена файлов (*.eml) электронных сообщений, которые будут загружены |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAppendMessages (16 of 16) {#beginappendmessages_16}

Начинает добавление сообщения в конец указанной папки

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAppendMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> fileNames, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка, которая получит почтовое сообщение |
| fileNames | Имена файлов (*.eml) электронных сообщений, которые будут загружены |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

