---
title: "ImapClient.ClientCapabilitiesAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ImapClient. Уведомляет сервер о поддерживаемых клиентом расширениях. Обратите внимание, что эта операция работает только если сервер поддерживает RFC5161. Подробнее https//tools.ietf.org/html/rfc5161"
type: docs
weight: 460
url: /ru/net/aspose.email.clients.imap/imapclient/clientcapabilitiesasync/
---
## ClientCapabilitiesAsync(params string[]) {#clientcapabilitiesasync_2}

Уведомляет сервер о том, какие расширения поддерживает клиент. Обратите внимание, эта операция работает только в случае, если сервер поддерживает RFC5161. Подробнее https://tools.ietf.org/html/rfc5161

```csharp
public Task<string[]> ClientCapabilitiesAsync(params string[] capabilityNames)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| capabilityNames | String[] | Массив возможностей, поддерживаемых клиентом |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ClientCapabilitiesAsync(IConnection, params string[]) {#clientcapabilitiesasync}

Уведомляет сервер о том, какие расширения поддерживает клиент. Обратите внимание, эта операция работает только в случае, если сервер поддерживает RFC5161. Подробнее https://tools.ietf.org/html/rfc5161

```csharp
public Task<string[]> ClientCapabilitiesAsync(IConnection connection, 
    params string[] capabilityNames)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| capabilityNames | String[] | Массив возможностей, поддерживаемых клиентом |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ClientCapabilitiesAsync(CancellationToken, params string[]) {#clientcapabilitiesasync_3}

Уведомляет сервер о том, какие расширения поддерживает клиент. Обратите внимание, эта операция работает только в случае, если сервер поддерживает RFC5161. Подробнее https://tools.ietf.org/html/rfc5161

```csharp
public Task<string[]> ClientCapabilitiesAsync(CancellationToken token, 
    params string[] capabilityNames)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |
| capabilityNames | String[] | Массив возможностей, поддерживаемых клиентом |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ClientCapabilitiesAsync(IConnection, CancellationToken, params string[]) {#clientcapabilitiesasync_1}

Уведомляет сервер о том, какие расширения поддерживает клиент. Обратите внимание, эта операция работает только в случае, если сервер поддерживает RFC5161. Подробнее https://tools.ietf.org/html/rfc5161

```csharp
public Task<string[]> ClientCapabilitiesAsync(IConnection connection, CancellationToken token, 
    params string[] capabilityNames)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |
| capabilityNames | String[] | Массив возможностей, поддерживаемых клиентом |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


