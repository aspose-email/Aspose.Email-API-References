---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginGetMessageThreads метод"
linktitle: "BeginGetMessageThreads"
articleTitle: "BeginGetMessageThreads"
second_title: "Aspose.Email for C++"
description: "Начинает асинхронное получение веток сообщений."
type: docs
weight: 230
url: /ru/cpp/aspose.email.clients.imap/imapclient/begingetmessagethreads/
---

## BeginGetMessageThreads (1 of 2) {#begingetmessagethreads_1}

Начинает асинхронное получение веток сообщений.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginGetMessageThreads(System::SharedPtr < BaseSearchConditions > conditions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| условия | Условия цепочки. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginGetMessageThreads (2 of 2) {#begingetmessagethreads_2}

Начинает асинхронное получение веток сообщений.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginGetMessageThreads(System::SharedPtr < IConnection > connection, System::SharedPtr < BaseSearchConditions > conditions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| условия | Условия цепочки. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

