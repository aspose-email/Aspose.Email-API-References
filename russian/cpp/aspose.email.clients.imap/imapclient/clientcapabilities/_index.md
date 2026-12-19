---
title: "Aspose::Email::Clients::Imap::ImapClient::ClientCapabilities метод"
linktitle: "ClientCapabilities"
articleTitle: "ClientCapabilities"
second_title: "Aspose.Email for C++"
description: "Уведомляет сервер о том, какие расширения поддерживает клиент."
type: docs
weight: 530
url: /ru/cpp/aspose.email.clients.imap/imapclient/clientcapabilities/
---

## ClientCapabilities (1 of 2) {#clientcapabilities_1}

Уведомляет сервер о том, какие расширения поддерживает клиент. Обратите внимание, эта операция работает только если сервер поддерживает RFC5161. Подробнее https://tools.ietf.org/html/rfc5161

**Returns:** Returns array with capabilities which are supported by a server.

```cpp
ClientCapabilities(const System::ArrayPtr< System::String > & capabilityNames)
```

| Параметр | Описание |
| --- | --- |
| capabilityNames | Массив возможностей, поддерживаемых клиентом |

---

## ClientCapabilities (2 of 2) {#clientcapabilities_2}

Уведомляет сервер о том, какие расширения поддерживает клиент. Обратите внимание, эта операция работает только если сервер поддерживает RFC5161. Подробнее https://tools.ietf.org/html/rfc5161

**Returns:** Returns array with capabilities which are supported by a server.

```cpp
ClientCapabilities(System::SharedPtr < IConnection > connection, const System::ArrayPtr< System::String > & capabilityNames)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| capabilityNames | Массив возможностей, поддерживаемых клиентом |

