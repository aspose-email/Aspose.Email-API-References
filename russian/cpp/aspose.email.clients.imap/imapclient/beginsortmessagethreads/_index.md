---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginSortMessageThreads метод"
linktitle: "BeginSortMessageThreads"
articleTitle: "BeginSortMessageThreads"
second_title: "Aspose.Email for C++"
description: "Начинает асинхронную сортировку веток сообщений."
type: docs
weight: 460
url: /ru/cpp/aspose.email.clients.imap/imapclient/beginsortmessagethreads/
---

## BeginSortMessageThreads (1 of 2) {#beginsortmessagethreads_1}

Начинает асинхронную сортировку веток сообщений.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSortMessageThreads(System::SharedPtr < IConnection > connection, System::SharedPtr < SortConditions > conditions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| условия | Условия сортировки. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginSortMessageThreads (2 of 2) {#beginsortmessagethreads_2}

Начинает асинхронную сортировку веток сообщений.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSortMessageThreads(System::SharedPtr < SortConditions > conditions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| условия | Условия сортировки. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

