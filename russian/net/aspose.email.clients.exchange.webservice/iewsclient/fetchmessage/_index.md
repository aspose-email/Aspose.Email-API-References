---
title: "IEWSClient.FetchMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Получает сообщение"
type: docs
weight: 810
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/fetchmessage/
---
## FetchMessage(string) {#fetchmessage}

Получает сообщение.

```csharp
public MailMessage FetchMessage(string messageUri)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | String | URI сообщения. |

### Возвращаемое значение

Возвращает сообщение

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessage(string, IEnumerable&lt;PropertyDescriptor&gt;) {#fetchmessage_1}

Получает сообщение с сервера

```csharp
public MailMessage FetchMessage(string messageUri, 
    IEnumerable<PropertyDescriptor> extendedProperties)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | String | URI сообщения |
| extendedProperties | IEnumerable`1 | Перечисление расширенных свойств |

### Возвращаемое значение

[`MailMessage`](../../../aspose.email/mailmessage/) that represents e-mail message, if custom properties have been found and set you can access them using [`Headers`](../../../aspose.email/mailmessage/headers/) collection.

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* равно `null` или `empty` |
| [ExchangeException](../../../aspose.email/exchangeexception/) | Не удалось получить сообщение |

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


