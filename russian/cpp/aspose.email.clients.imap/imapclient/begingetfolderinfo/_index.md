---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginGetFolderInfo метод"
linktitle: "BeginGetFolderInfo"
articleTitle: "BeginGetFolderInfo"
second_title: "Aspose.Email for C++"
description: "Начинает асинхронный список папок."
type: docs
weight: 220
url: /ru/cpp/aspose.email.clients.imap/imapclient/begingetfolderinfo/
---

## BeginGetFolderInfo (1 of 6) {#begingetfolderinfo_1}

Начинает асинхронный список папок.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginGetFolderInfo(System::SharedPtr < IConnection > connection, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка, о которой нужно получить информацию |

---

## BeginGetFolderInfo (2 of 6) {#begingetfolderinfo_2}

Начинает асинхронный список папок.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginGetFolderInfo(System::SharedPtr < IConnection > connection, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка, о которой нужно получить информацию |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginGetFolderInfo (3 of 6) {#begingetfolderinfo_3}

Начинает асинхронный список папок.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginGetFolderInfo(System::SharedPtr < IConnection > connection, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка, о которой нужно получить информацию |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginGetFolderInfo (4 of 6) {#begingetfolderinfo_4}

Начинает асинхронный список папок.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginGetFolderInfo(System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка, о которой нужно получить информацию |

---

## BeginGetFolderInfo (5 of 6) {#begingetfolderinfo_5}

Начинает асинхронный список папок.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginGetFolderInfo(System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка, о которой нужно получить информацию |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginGetFolderInfo (6 of 6) {#begingetfolderinfo_6}

Начинает асинхронный список папок.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginGetFolderInfo(System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка, о которой нужно получить информацию |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

