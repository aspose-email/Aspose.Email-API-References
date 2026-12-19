---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginSetQuota метод"
linktitle: "BeginSetQuota"
articleTitle: "BeginSetQuota"
second_title: "Aspose.Email for C++"
description: "Начинает установку информации о квоте"
type: docs
weight: 450
url: /ru/cpp/aspose.email.clients.imap/imapclient/beginsetquota/
---

## BeginSetQuota (1 of 6) {#beginsetquota_1}

Начинает установку информации о квоте

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSetQuota(System::SharedPtr < IConnection > connection, System::String quotaRootName, System::String resourceName, int32_t resourceLimit)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| quotaRootName | имя корневой квоты |
| resourceName | имя ресурса |
| resourceLimit | ограничение ресурса |

---

## BeginSetQuota (2 of 6) {#beginsetquota_2}

Начинает установку информации о квоте

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSetQuota(System::SharedPtr < IConnection > connection, System::String quotaRootName, System::String resourceName, int32_t resourceLimit, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| quotaRootName | имя корневой квоты |
| resourceName | имя ресурса |
| resourceLimit | ограничение ресурса |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSetQuota (3 of 6) {#beginsetquota_3}

Начинает установку информации о квоте

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSetQuota(System::SharedPtr < IConnection > connection, System::String quotaRootName, System::String resourceName, int32_t resourceLimit, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| quotaRootName | имя корневой квоты |
| resourceName | имя ресурса |
| resourceLimit | ограничение ресурса |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginSetQuota (4 of 6) {#beginsetquota_4}

Начинает установку информации о квоте

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSetQuota(System::String quotaRootName, System::String resourceName, int32_t resourceLimit)
```

| Параметр | Описание |
| --- | --- |
| quotaRootName | имя корневой квоты |
| resourceName | имя ресурса |
| resourceLimit | ограничение ресурса |

---

## BeginSetQuota (5 of 6) {#beginsetquota_5}

Начинает установку информации о квоте

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSetQuota(System::String quotaRootName, System::String resourceName, int32_t resourceLimit, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| quotaRootName | имя корневой квоты |
| resourceName | имя ресурса |
| resourceLimit | ограничение ресурса |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSetQuota (6 of 6) {#beginsetquota_6}

Начинает установку информации о квоте

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSetQuota(System::String quotaRootName, System::String resourceName, int32_t resourceLimit, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| quotaRootName | имя корневой квоты |
| resourceLimit | Ограничение ресурса. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |
| resourceName | Имя ресурса. |

