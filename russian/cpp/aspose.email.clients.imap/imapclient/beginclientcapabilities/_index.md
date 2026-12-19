---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginClientCapabilities метод"
linktitle: "BeginClientCapabilities"
articleTitle: "BeginClientCapabilities"
second_title: "Aspose.Email for C++"
description: "Уведомляет сервер, какие расширения поддерживаются клиентом асинхронно."
type: docs
weight: 100
url: /ru/cpp/aspose.email.clients.imap/imapclient/beginclientcapabilities/
---

## BeginClientCapabilities (1 of 6) {#beginclientcapabilities_1}

Асинхронно уведомляет сервер о том, какие расширения поддерживает клиент. Обратите внимание, что эта операция работает только в случае, если сервер поддерживает RFC5161. Подробнее https://tools.ietf.org/html/rfc5161

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginClientCapabilities(const System::ArrayPtr< System::String > & capabilityNames)
```

| Параметр | Описание |
| --- | --- |
| capabilityNames | Массив возможностей, поддерживаемых клиентом |

---

## BeginClientCapabilities (2 of 6) {#beginclientcapabilities_2}

Асинхронно уведомляет сервер о том, какие расширения поддерживает клиент. Обратите внимание, что эта операция работает только в случае, если сервер поддерживает RFC5161. Подробнее https://tools.ietf.org/html/rfc5161

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginClientCapabilities(System::ArrayPtr< System::String > capabilityNames, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| capabilityNames | Массив возможностей, поддерживаемых клиентом |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginClientCapabilities (3 of 6) {#beginclientcapabilities_3}

Асинхронно уведомляет сервер о том, какие расширения поддерживает клиент. Обратите внимание, что эта операция работает только в случае, если сервер поддерживает RFC5161. Подробнее https://tools.ietf.org/html/rfc5161

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginClientCapabilities(System::ArrayPtr< System::String > capabilityNames, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| capabilityNames | Массив возможностей, поддерживаемых клиентом |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginClientCapabilities (4 of 6) {#beginclientcapabilities_4}

Асинхронно уведомляет сервер о том, какие расширения поддерживает клиент. Обратите внимание, что эта операция работает только в случае, если сервер поддерживает RFC5161. Подробнее https://tools.ietf.org/html/rfc5161

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginClientCapabilities(System::SharedPtr < IConnection > connection, const System::ArrayPtr< System::String > & capabilityNames)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| capabilityNames | Массив возможностей, поддерживаемых клиентом |

---

## BeginClientCapabilities (5 of 6) {#beginclientcapabilities_5}

Асинхронно уведомляет сервер о том, какие расширения поддерживает клиент. Обратите внимание, что эта операция работает только в случае, если сервер поддерживает RFC5161. Подробнее https://tools.ietf.org/html/rfc5161

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginClientCapabilities(System::SharedPtr < IConnection > connection, System::ArrayPtr< System::String > capabilityNames, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| capabilityNames | Массив возможностей, поддерживаемых клиентом |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginClientCapabilities (6 of 6) {#beginclientcapabilities_6}

Асинхронно уведомляет сервер о том, какие расширения поддерживает клиент. Обратите внимание, что эта операция работает только в случае, если сервер поддерживает RFC5161. Подробнее https://tools.ietf.org/html/rfc5161

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginClientCapabilities(System::SharedPtr < IConnection > connection, System::ArrayPtr< System::String > capabilityNames, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| capabilityNames | Массив возможностей, поддерживаемых клиентом |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

