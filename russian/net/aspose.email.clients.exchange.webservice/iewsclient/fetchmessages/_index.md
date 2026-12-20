---
title: "IEWSClient.FetchMessages"
second_title: "Aspose.Email для .NET справка по API"
description: "IEWSClient метод. Получает указанные сообщения"
type: docs
weight: 820
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/fetchmessages/
---
## FetchMessages(IEnumerable&lt;string&gt;, IEnumerable&lt;PropertyDescriptor&gt;) {#fetchmessages_2}

Получает указанные сообщения

```csharp
public MailMessageCollection FetchMessages(IEnumerable<string> uris, 
    IEnumerable<PropertyDescriptor> extendedProperties)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| uri | IEnumerable`1 | StringCollection, содержащий URI сообщений для получения |
| extendedProperties | IEnumerable`1 | Перечисление расширенных свойств |

### Возвращаемое значение

Коллекция [`MailMessageCollection`](../../../aspose.email/mailmessagecollection/) содержащая полученные сообщения

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *uris* равно `null` |

### См. также

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessages(IEnumerable&lt;string&gt;) {#fetchmessages_1}

Получает указанные сообщения

```csharp
public MailMessageCollection FetchMessages(IEnumerable<string> uris)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| uri | IEnumerable`1 | StringCollection, содержащий URI сообщений для получения |

### Возвращаемое значение

Коллекция [`MailMessageCollection`](../../../aspose.email/mailmessagecollection/) содержащая полученные сообщения

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *uris* равно `null` |

### См. также

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessages(IEnumerable&lt;ExchangeMessageInfo&gt;) {#fetchmessages}

Получает указанные сообщения

```csharp
public MailMessageCollection FetchMessages(IEnumerable<ExchangeMessageInfo> messageInfos)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageInfos | IEnumerable`1 | Коллекция IEnumerable&lt;ExchangeMessageInfo&gt; \"/&gt;\" сообщений для получения |

### Возвращаемое значение

Коллекция [`MailMessageCollection`](../../../aspose.email/mailmessagecollection/) содержащая полученные сообщения

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *messageInfos* равно `null` |

### См. также

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* class [ExchangeMessageInfo](../../../aspose.email.clients.exchange/exchangemessageinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessages(StringCollection) {#fetchmessages_3}

Получает указанные сообщения

```csharp
public MailMessageCollection FetchMessages(StringCollection messageUris)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUris | StringCollection | StringCollection, содержащий URI сообщений для получения |

### Возвращаемое значение

Коллекция [`MailMessageCollection`](../../../aspose.email/mailmessagecollection/) содержащая полученные сообщения

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *messageUris* равно `null` |

### См. также

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


