---
title: "IAsyncImapClient.ClientCapabilitiesAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncImapClient. Уведомляет сервер о том, какие расширения поддерживает клиент. Обратите внимание, что эта операция работает только если сервер поддерживает RFC5161. Подробнее https//tools.ietf.org/html/rfc5161"
type: docs
weight: 60
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/clientcapabilitiesasync/
---
## IAsyncImapClient.ClientCapabilitiesAsync method

Уведомляет сервер о том, какие расширения поддерживает клиент. Обратите внимание, эта операция работает только в случае, если сервер поддерживает RFC5161. Подробнее https://tools.ietf.org/html/rfc5161

```csharp
public Task<IEnumerable<string>> ClientCapabilitiesAsync(IEnumerable<string> capabilityNames, 
    IConnection connection = null, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IEnumerable`1 | Подключение к серверу |
| token | IConnection | Распространяет уведомление о том, что операции следует отменить. |
| capabilityNames | CancellationToken | Массив возможностей, поддерживаемых клиентом |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


