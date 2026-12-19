---
title: "IDeliveryServiceClient"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет контракт для DeliveryServiceClient"
type: docs
weight: 776
url: /ru/java/com.aspose.email/ideliveryserviceclient/
---

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable
```
public interface IDeliveryServiceClient extends System.IDisposable
```

Представляет контракт для DeliveryServiceClient
## Методы

| Метод | Описание |
| --- | --- |
| [send(MailMessage message)](#send-com.aspose.email.MailMessage-) | Отправляет письмо синхронно |
| [send(MailMessage message, List<String> tags, CancellationToken token)](#send-com.aspose.email.MailMessage-java.util.List-java.lang.String--com.aspose.email.CancellationToken-) | Отправляет письмо синхронно |
### send(MailMessage message) {#send-com.aspose.email.MailMessage-}
```
public abstract DeliveryServiceResponse send(MailMessage message)
```


Отправляет письмо синхронно

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | MailMessage, представляющий электронное сообщение. |

**Returns:**
[DeliveryServiceResponse](../../com.aspose.email/deliveryserviceresponse) - 
### send(MailMessage message, List<String> tags, CancellationToken token) {#send-com.aspose.email.MailMessage-java.util.List-java.lang.String--com.aspose.email.CancellationToken-}
```
public abstract DeliveryServiceResponse send(MailMessage message, List<String> tags, CancellationToken token)
```


Отправляет письмо синхронно

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | MailMessage, представляющий электронное сообщение. |
| tags | java.util.List<java.lang.String> |  |
| token | com.aspose.email.CancellationToken |  |

**Returns:**
[DeliveryServiceResponse](../../com.aspose.email/deliveryserviceresponse) - 
