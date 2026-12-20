---
title: "IEWSClient.ListMessages"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Список сообщений."
type: docs
weight: 1140
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/listmessages/
---
## ListMessages(string) {#listmessages_2}

Перечисляет сообщения.

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | Папка. |

### Возвращаемое значение

Коллекция [`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)

### См. также

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, ExchangeListMessagesOptions) {#listmessages_3}

Перечисляет сообщения.

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder, 
    ExchangeListMessagesOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | Папка. |
| options | ExchangeListMessagesOptions | Указывает настройки листинга |

### Возвращаемое значение

Коллекция [`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)

### См. также

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* enum [ExchangeListMessagesOptions](../../../aspose.email.clients.exchange/exchangelistmessagesoptions/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, int) {#listmessages_8}

Перечисляет сообщения.

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder, int maxNumberOfMessages)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | Папка. |
| maxNumberOfMessages | Int32 | Максимальное количество сообщений |

### Возвращаемое значение

Коллекция [`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)

### См. также

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, int, ExchangeListMessagesOptions) {#listmessages_9}

Перечисляет сообщения.

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder, int maxNumberOfMessages, 
    ExchangeListMessagesOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | Папка. |
| maxNumberOfMessages | Int32 | Максимальное количество сообщений |
| options | ExchangeListMessagesOptions | Указывает настройки листинга |

### Возвращаемое значение

Коллекция [`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)

### См. также

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* enum [ExchangeListMessagesOptions](../../../aspose.email.clients.exchange/exchangelistmessagesoptions/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, string, bool) {#listmessages_13}

Вывести сообщения в указанной папке

```csharp
public ExchangeMessageInfoCollection ListMessages(string mailbox, string folder, bool recursive)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| почтовый ящик | String | Почтовый ящик, используемый для инициализации класса идентификатора папки. |
| папка | String | Папка для поиска сообщений |
| рекурсивный | Boolean | Указывает, выполнять ли рекурсивный вывод |

### Возвращаемое значение

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder

### См. также

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, string, MailQuery) {#listmessages_12}

Перечислить сообщения в указанной папке.

```csharp
public ExchangeMessageInfoCollection ListMessages(string mailbox, string folder, MailQuery query)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| почтовый ящик | String | Почтовый ящик, используемый для инициализации класса идентификатора папки. |
| папка | String | Папка для поиска сообщений. |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) который представляет критерии поиска сообщений. |

### Возвращаемое значение

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### См. также

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, bool) {#listmessages_7}

Вывести сообщения в указанной папке

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder, bool recursive)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | Папка для поиска сообщений |
| рекурсивный | Boolean | Указывает, выполнять ли рекурсивный вывод |

### Возвращаемое значение

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder

### См. также

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, ExchangeListMessagesOptions, IEnumerable&lt;PropertyDescriptor&gt;) {#listmessages_4}

Вывести сообщения в указанной папке

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder, 
    ExchangeListMessagesOptions options, IEnumerable<PropertyDescriptor> extendedProperties)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | Папка для поиска сообщений |
| options | ExchangeListMessagesOptions | Указывает настройки листинга |
| extendedProperties | IEnumerable`1 | Расширенные свойства полученных сообщений |

### Возвращаемое значение

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder

### См. также

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* enum [ExchangeListMessagesOptions](../../../aspose.email.clients.exchange/exchangelistmessagesoptions/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, MailQuery) {#listmessages_5}

Перечислить сообщения в указанной папке.

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder, MailQuery query)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | Папка для поиска сообщений. |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) который представляет критерии поиска сообщений. |

### Возвращаемое значение

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### См. также

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, MailQuery, bool) {#listmessages_6}

Перечислить сообщения в указанной папке.

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder, MailQuery query, bool recursive)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | Папка для поиска сообщений. |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) который представляет критерии поиска сообщений. |
| рекурсивный | Boolean | Указывает, является ли листинг рекурсивным или нет. |

### Возвращаемое значение

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### См. также

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, int, MailQuery, bool) {#listmessages_11}

Перечислить сообщения в указанной папке.

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder, int maxNumberOfMessages, 
    MailQuery query, bool recursive)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | Папка для поиска сообщений. |
| maxNumberOfMessages | Int32 | Максимальное количество сообщений. |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) который представляет критерии поиска сообщений. |
| рекурсивный | Boolean | Указывает, является ли листинг рекурсивным или нет. |

### Возвращаемое значение

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### См. также

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IEnumerable&lt;string&gt;) {#listmessages_1}

Перечислить сообщения в указанной папке.

```csharp
public ExchangeMessageInfoCollection ListMessages(IEnumerable<string> iDs)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| ИДы | IEnumerable`1 | Перечисление идентификаторов сообщений |

### Возвращаемое значение

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages with.

### См. также

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages() {#listmessages}

Перечислить сообщения во входящей папке.

```csharp
public ExchangeMessageInfoCollection ListMessages()
```

### Возвращаемое значение

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) from inbox folder.

### См. также

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, int, MailQuery) {#listmessages_10}

Перечислить сообщения в указанной папке.

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder, int maxNumberOfMessages, 
    MailQuery query)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | Папка для поиска сообщений. |
| maxNumberOfMessages | Int32 | Максимальное количество сообщений. |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) который представляет критерии поиска сообщений. |

### Возвращаемое значение

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### См. также

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


