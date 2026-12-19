---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginUnselectFolder метод"
linktitle: "BeginUnselectFolder"
articleTitle: "BeginUnselectFolder"
second_title: "Aspose.Email for C++"
description: "Начинает постоянное удаление всех сообщений, помеченных как удалённые, для текущей выбранной папки, и асинхронно удаляет состояние выбранности для текущей папки."
type: docs
weight: 490
url: /ru/cpp/aspose.email.clients.imap/imapclient/beginunselectfolder/
---

## BeginUnselectFolder (1 of 12) {#beginunselectfolder_1}

Начинает постоянное удаление всех сообщений, помеченных как удалённые, для текущей выбранной папки, и асинхронно удаляет состояние выбранности для текущей папки.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder()
```

---

## BeginUnselectFolder (2 of 12) {#beginunselectfolder_2}

Снимает выделение с папки, которая в данный момент выбрана асинхронно. Если свойство doNotExpunge равно true, все сообщения, помеченные как удалённые, удаляются, иначе удаление отменяется. Обратите внимание, что эта операция работает только в случае, если сервер поддерживает RFC3691. Подробнее https://tools.ietf.org/html/rfc3691

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder(bool doNotExpunge)
```

| Параметр | Описание |
| --- | --- |
| doNotExpunge | Указывает, следует ли удалять сообщения, помеченные как удалённые. |

---

## BeginUnselectFolder (3 of 12) {#beginunselectfolder_3}

Снимает выделение с папки, которая в данный момент выбрана асинхронно. Если свойство doNotExpunge равно true, все сообщения, помеченные как удалённые, удаляются, иначе удаление отменяется. Обратите внимание, что эта операция работает только в случае, если сервер поддерживает RFC3691. Подробнее https://tools.ietf.org/html/rfc3691

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder(bool doNotExpunge, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| doNotExpunge | Указывает, следует ли удалять сообщения, помеченные как удалённые. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginUnselectFolder (4 of 12) {#beginunselectfolder_4}

Снимает выделение с папки, которая в данный момент выбрана асинхронно. Если свойство doNotExpunge равно true, все сообщения, помеченные как удалённые, удаляются, иначе удаление отменяется. Обратите внимание, что эта операция работает только в случае, если сервер поддерживает RFC3691. Подробнее https://tools.ietf.org/html/rfc3691

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder(bool doNotExpunge, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| doNotExpunge | Указывает, следует ли удалять сообщения, помеченные как удалённые. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginUnselectFolder (5 of 12) {#beginunselectfolder_5}

Начинает постоянное удаление всех сообщений, помеченных как удалённые, для текущей выбранной папки, и асинхронно удаляет состояние выбранности для текущей папки.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder(System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginUnselectFolder (6 of 12) {#beginunselectfolder_6}

Начинает постоянное удаление всех сообщений, помеченных как удалённые, для текущей выбранной папки, и асинхронно удаляет состояние выбранности для текущей папки.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder(System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginUnselectFolder (7 of 12) {#beginunselectfolder_7}

Начинает постоянное удаление всех сообщений, помеченных как удалённые, для текущей выбранной папки, и асинхронно удаляет состояние выбранности для текущей папки.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder(System::SharedPtr < IConnection > connection)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |

---

## BeginUnselectFolder (8 of 12) {#beginunselectfolder_8}

Снимает выделение с папки, которая в данный момент выбрана асинхронно. Если свойство doNotExpunge равно true, все сообщения, помеченные как удалённые, удаляются, иначе удаление отменяется. Обратите внимание, что эта операция работает только в случае, если сервер поддерживает RFC3691. Подробнее https://tools.ietf.org/html/rfc3691

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder(System::SharedPtr < IConnection > connection, bool doNotExpunge)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| doNotExpunge | Указывает, следует ли удалять сообщения, помеченные как удалённые. |

---

## BeginUnselectFolder (9 of 12) {#beginunselectfolder_9}

Снимает выделение с папки, которая в данный момент выбрана асинхронно. Если свойство doNotExpunge равно true, все сообщения, помеченные как удалённые, удаляются, иначе удаление отменяется. Обратите внимание, что эта операция работает только в случае, если сервер поддерживает RFC3691. Подробнее https://tools.ietf.org/html/rfc3691

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder(System::SharedPtr < IConnection > connection, bool doNotExpunge, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| doNotExpunge | Указывает, следует ли удалять сообщения, помеченные как удалённые. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginUnselectFolder (10 of 12) {#beginunselectfolder_10}

Снимает выделение с папки, которая в данный момент выбрана асинхронно. Если свойство doNotExpunge равно true, все сообщения, помеченные как удалённые, удаляются, иначе удаление отменяется. Обратите внимание, что эта операция работает только в случае, если сервер поддерживает RFC3691. Подробнее https://tools.ietf.org/html/rfc3691

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder(System::SharedPtr < IConnection > connection, bool doNotExpunge, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| doNotExpunge | Указывает, следует ли удалять сообщения, помеченные как удалённые. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginUnselectFolder (11 of 12) {#beginunselectfolder_11}

Начинает постоянное удаление всех сообщений, помеченных как удалённые, для текущей выбранной папки, и асинхронно удаляет состояние выбранности для текущей папки.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder(System::SharedPtr < IConnection > connection, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginUnselectFolder (12 of 12) {#beginunselectfolder_12}

Начинает постоянное удаление всех сообщений, помеченных как удалённые, для текущей выбранной папки, и асинхронно удаляет состояние выбранности для текущей папки.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder(System::SharedPtr < IConnection > connection, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

