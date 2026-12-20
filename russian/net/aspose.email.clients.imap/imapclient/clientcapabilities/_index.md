---
title: "ImapClient.ClientCapabilities"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ImapClient. Уведомляет сервер о поддерживаемых клиентом расширениях. Обратите внимание, что эта операция работает только если сервер поддерживает RFC5161. Подробнее https//tools.ietf.org/html/rfc5161"
type: docs
weight: 450
url: /ru/net/aspose.email.clients.imap/imapclient/clientcapabilities/
---
## ClientCapabilities(params string[]) {#clientcapabilities_1}

Уведомляет сервер о том, какие расширения поддерживает клиент. Обратите внимание, эта операция работает только в случае, если сервер поддерживает RFC5161. Подробнее https://tools.ietf.org/html/rfc5161

```csharp
public string[] ClientCapabilities(params string[] capabilityNames)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| capabilityNames | String[] | Массив возможностей, поддерживаемых клиентом |

### Возвращаемое значение

Возвращает массив возможностей, поддерживаемых сервером.

### См. также

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ClientCapabilities(IConnection, params string[]) {#clientcapabilities}

Уведомляет сервер о том, какие расширения поддерживает клиент. Обратите внимание, эта операция работает только в случае, если сервер поддерживает RFC5161. Подробнее https://tools.ietf.org/html/rfc5161

```csharp
public string[] ClientCapabilities(IConnection connection, params string[] capabilityNames)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| capabilityNames | String[] | Массив возможностей, поддерживаемых клиентом |

### Возвращаемое значение

Возвращает массив возможностей, поддерживаемых сервером.

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


