---
title: "IEWSClient.FetchMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。获取消息"
type: docs
weight: 810
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/fetchmessage/
---
## FetchMessage(string) {#fetchmessage}

获取该消息。

```csharp
public MailMessage FetchMessage(string messageUri)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | 字符串 | 消息的 URI。 |

### 返回值

返回一条消息

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessage(string, IEnumerable&lt;PropertyDescriptor&gt;) {#fetchmessage_1}

从服务器获取消息

```csharp
public MailMessage FetchMessage(string messageUri, 
    IEnumerable<PropertyDescriptor> extendedProperties)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | 字符串 | 消息的 URI |
| extendedProperties | IEnumerable`1 | 扩展属性的枚举 |

### 返回值

[`MailMessage`](../../../aspose.email/mailmessage/) that represents e-mail message, if custom properties have been found and set you can access them using [`Headers`](../../../aspose.email/mailmessage/headers/) collection.

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* 为 `null` 或 `empty` |
| [ExchangeException](../../../aspose.email/exchangeexception/) | 无法获取消息 |

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


