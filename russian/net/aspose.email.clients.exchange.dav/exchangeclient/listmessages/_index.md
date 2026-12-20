---
title: "ExchangeClient.ListMessages"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ExchangeClient. Выводит сообщения"
type: docs
weight: 280
url: /ru/net/aspose.email.clients.exchange.dav/exchangeclient/listmessages/
---
## ListMessages(string) {#listmessages}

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
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, int) {#listmessages_4}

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
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, string, bool) {#listmessages_7}

Перечисляет сообщения.

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder, string messageClass, 
    bool recursive)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | Папка. |
| messageClass | String | Класс сообщения. |
| рекурсивный | Boolean | если установлено `true` [recursive]. |

### См. также

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, bool) {#listmessages_3}

Вывести сообщения в указанной папке

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder, bool recursive)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | URI папки |
| рекурсивный | Boolean | Указывает, является ли листинг рекурсивным или нет. |

### Возвращаемое значение

Коллекция сведений о сообщениях

### См. также

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, string) {#listmessages_6}

Перечисляет сообщения.

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder, string query)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | Папка. |
| запрос | String | Запрос. |

### См. также

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, MailQuery, bool) {#listmessages_2}

Перечисляет сообщения.

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder, MailQuery query, bool recursive)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | URI папки, содержащей сообщения. |
| query | MailQuery | Объект [`MailQuery`](../../../aspose.email.tools.search/mailquery/), представляющий критерии поиска. |
| рекурсивный | Boolean | Указывает, является ли листинг рекурсивным или нет. |

### Возвращаемое значение

Коллекция информации о сообщениях.

### См. также

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, ExchangeListMessagesOptions) {#listmessages_1}

Выводит почтовые сообщения в указанной папке.

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder, 
    ExchangeListMessagesOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | URL папки |
| options | ExchangeListMessagesOptions | Указывает настройки листинга |

### Возвращаемое значение

Коллекция [`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/).

### См. также

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* enum [ExchangeListMessagesOptions](../../../aspose.email.clients.exchange/exchangelistmessagesoptions/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, int, ExchangeListMessagesOptions) {#listmessages_5}

Вывести сообщения в указанной папке

```csharp
public ExchangeMessageInfoCollection ListMessages(string folder, int maxNumberOfMessages, 
    ExchangeListMessagesOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | URI папки |
| maxNumberOfMessages | Int32 | Максимальное количество сообщений |
| options | ExchangeListMessagesOptions | Указывает настройки листинга |

### Возвращаемое значение

Коллекция сведений о сообщениях

### См. также

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* enum [ExchangeListMessagesOptions](../../../aspose.email.clients.exchange/exchangelistmessagesoptions/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


