---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginSelectFolder метод"
linktitle: "BeginSelectFolder"
articleTitle: "BeginSelectFolder"
second_title: "Aspose.Email for C++"
description: "Начинает асинхронный выбор указанной папки."
type: docs
weight: 440
url: /ru/cpp/aspose.email.clients.imap/imapclient/beginselectfolder/
---

## BeginSelectFolder (1 of 8) {#beginselectfolder_1}

Начинает асинхронный выбор указанной папки.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSelectFolder(System::SharedPtr < IConnection > connection, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Имя папки. |

---

## BeginSelectFolder (2 of 8) {#beginselectfolder_2}

Начинает асинхронный выбор указанной папки.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSelectFolder(System::SharedPtr < IConnection > connection, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Имя папки. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSelectFolder (3 of 8) {#beginselectfolder_3}

Начинает асинхронный выбор указанной папки.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSelectFolder(System::SharedPtr < IConnection > connection, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Имя папки. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginSelectFolder (4 of 8) {#beginselectfolder_4}

Начинает асинхронный выбор указанной папки.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSelectFolder(System::SharedPtr < IConnection > connection, System::String folderName, System::Nullable< bool > readOnly, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Имя папки. |
| readOnly | Указывает, должна ли папка быть выбрана только для чтения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginSelectFolder (5 of 8) {#beginselectfolder_5}

Начинает асинхронный выбор указанной папки.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSelectFolder(System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| folderName | Имя папки. |

---

## BeginSelectFolder (6 of 8) {#beginselectfolder_6}

Начинает асинхронный выбор указанной папки.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSelectFolder(System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| folderName | Имя папки. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSelectFolder (7 of 8) {#beginselectfolder_7}

Начинает асинхронный выбор указанной папки.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSelectFolder(System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| folderName | Имя папки. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginSelectFolder (8 of 8) {#beginselectfolder_8}

Начинает асинхронный выбор указанной папки.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSelectFolder(System::String folderName, System::Nullable< bool > readOnly, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| folderName | Имя папки. |
| readOnly | Указывает, должна ли папка быть выбрана только для чтения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

