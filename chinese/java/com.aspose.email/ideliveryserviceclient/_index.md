---
title: "IDeliveryServiceClient"
second_title: "Aspose.Email for Java API 参考"
description: "表示 DeliveryServiceClient 的契约。"
type: docs
weight: 776
url: /zh/java/com.aspose.email/ideliveryserviceclient/
---

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable
```
public interface IDeliveryServiceClient extends System.IDisposable
```

表示 DeliveryServiceClient 的契约。
## 方法

| 方法 | 描述 |
| --- | --- |
| [send(MailMessage message)](#send-com.aspose.email.MailMessage-) | 同步发送电子邮件 |
| [send(MailMessage message, List<String> tags, CancellationToken token)](#send-com.aspose.email.MailMessage-java.util.List-java.lang.String--com.aspose.email.CancellationToken-) | 同步发送电子邮件 |
### send(MailMessage message) {#send-com.aspose.email.MailMessage-}
```
public abstract DeliveryServiceResponse send(MailMessage message)
```


同步发送电子邮件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 表示电子邮件的 MailMessage 对象。 |

**Returns:**
[DeliveryServiceResponse](../../com.aspose.email/deliveryserviceresponse) - 
### send(MailMessage message, List<String> tags, CancellationToken token) {#send-com.aspose.email.MailMessage-java.util.List-java.lang.String--com.aspose.email.CancellationToken-}
```
public abstract DeliveryServiceResponse send(MailMessage message, List<String> tags, CancellationToken token)
```


同步发送电子邮件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 表示电子邮件的 MailMessage 对象。 |
| tags | java.util.List<java.lang.String> |  |
| token | com.aspose.email.CancellationToken |  |

**Returns:**
[DeliveryServiceResponse](../../com.aspose.email/deliveryserviceresponse) - 
