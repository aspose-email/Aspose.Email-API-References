---
title: "Pop3Client.ListMessagesAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод Pop3Client. Перечисляет сообщения. Получает информацию для каждого сообщения"
type: docs
weight: 300
url: /ru/net/aspose.email.clients.pop3/pop3client/listmessagesasync/
---
## ListMessagesAsync(IConnection) {#listmessagesasync_1}

Список сообщений. Получает информацию для каждого сообщения

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(IConnection connection)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |

### Возвращаемое значение

Объект Task с делегатом для этой операции

## Замечания

Обратите внимание, что сообщения, помеченные как удалённые, не отображаются в списке

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, bool) {#listmessagesasync_8}

Список сообщений. Получает информацию для каждого сообщения

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(IConnection connection, 
    bool closeTransaction)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| closeTransaction | Boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

## Замечания

Обратите внимание, что сообщения, помеченные как удалённые, не отображаются в списке

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, MailQuery) {#listmessagesasync_6}

Перечисляет сообщения.

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(IConnection connection, MailQuery query)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| query | MailQuery | Объект [`MailQuery`](../../../aspose.email.tools.search/mailquery/). |

### Возвращаемое значение

Коллекция объектов Pop3MessageInfo.

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, Pop3ListFields) {#listmessagesasync_2}

Перечисляет сообщения.

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(IConnection connection, 
    Pop3ListFields fields)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| поля | Pop3ListFields | Поля, которые мы хотим получить |

### Возвращаемое значение

Объект Task с делегатом для этой операции

## Замечания

Обратите внимание, что сообщения, помеченные как удалённые, не отображаются в списке

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, Pop3ListFields, bool, MailQuery) {#listmessagesasync_3}

Перечисляет сообщения.

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(IConnection connection, 
    Pop3ListFields fields, bool closeTransaction, MailQuery query)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| поля | Pop3ListFields | Поля, которые мы хотим получить |
| closeTransaction | Boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |
| query | MailQuery | Объект [`MailQuery`](../../../aspose.email.tools.search/mailquery/). |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync() {#listmessagesasync}

Список сообщений. Получает информацию для каждого сообщения

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync()
```

### Возвращаемое значение

Объект Task с делегатом для этой операции

## Замечания

Обратите внимание, что сообщения, помеченные как удалённые, не отображаются в списке

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(bool) {#listmessagesasync_17}

Список сообщений. Получает информацию для каждого сообщения

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(bool closeTransaction)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| closeTransaction | Boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

## Замечания

Обратите внимание, что сообщения, помеченные как удалённые, не отображаются в списке

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(MailQuery) {#listmessagesasync_15}

Перечисляет сообщения.

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(MailQuery query)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| query | MailQuery | Объект [`MailQuery`](../../../aspose.email.tools.search/mailquery/). |

### Возвращаемое значение

Коллекция объектов Pop3MessageInfo.

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(Pop3ListFields) {#listmessagesasync_11}

Перечисляет сообщения.

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(Pop3ListFields fields)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поля | Pop3ListFields | Поля, которые мы хотим получить |

### Возвращаемое значение

Объект Task с делегатом для этой операции

## Замечания

Обратите внимание, что сообщения, помеченные как удалённые, не отображаются в списке

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(Pop3ListFields, bool, MailQuery) {#listmessagesasync_12}

Перечисляет сообщения.

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(Pop3ListFields fields, 
    bool closeTransaction, MailQuery query)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поля | Pop3ListFields | Поля, которые мы хотим получить |
| closeTransaction | Boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |
| query | MailQuery | Объект [`MailQuery`](../../../aspose.email.tools.search/mailquery/). |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, CancellationToken) {#listmessagesasync_10}

Список сообщений. Получает информацию для каждого сообщения

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(IConnection connection, 
    CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

## Замечания

Обратите внимание, что сообщения, помеченные как удалённые, не отображаются в списке

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, bool, CancellationToken) {#listmessagesasync_9}

Список сообщений. Получает информацию для каждого сообщения

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(IConnection connection, 
    bool closeTransaction, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| closeTransaction | Boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

## Замечания

Обратите внимание, что сообщения, помеченные как удалённые, не отображаются в списке

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, MailQuery, CancellationToken) {#listmessagesasync_7}

Перечисляет сообщения.

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(IConnection connection, MailQuery query, 
    CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| query | MailQuery | Объект [`MailQuery`](../../../aspose.email.tools.search/mailquery/). |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Коллекция объектов Pop3MessageInfo.

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, Pop3ListFields, CancellationToken) {#listmessagesasync_5}

Перечисляет сообщения.

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(IConnection connection, 
    Pop3ListFields fields, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| поля | Pop3ListFields | Поля, которые мы хотим получить |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

## Замечания

Обратите внимание, что сообщения, помеченные как удалённые, не отображаются в списке

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IConnection, Pop3ListFields, bool, MailQuery, CancellationToken) {#listmessagesasync_4}

Перечисляет сообщения.

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(IConnection connection, 
    Pop3ListFields fields, bool closeTransaction, MailQuery query, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| поля | Pop3ListFields | Поля, которые мы хотим получить |
| closeTransaction | Boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |
| query | MailQuery | Объект [`MailQuery`](../../../aspose.email.tools.search/mailquery/). |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(CancellationToken) {#listmessagesasync_19}

Список сообщений. Получает информацию для каждого сообщения

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

## Замечания

Обратите внимание, что сообщения, помеченные как удалённые, не отображаются в списке

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(bool, CancellationToken) {#listmessagesasync_18}

Список сообщений. Получает информацию для каждого сообщения

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(bool closeTransaction, 
    CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| closeTransaction | Boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

## Замечания

Обратите внимание, что сообщения, помеченные как удалённые, не отображаются в списке

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(MailQuery, CancellationToken) {#listmessagesasync_16}

Перечисляет сообщения.

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(MailQuery query, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| query | MailQuery | Объект [`MailQuery`](../../../aspose.email.tools.search/mailquery/). |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Коллекция объектов Pop3MessageInfo.

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(Pop3ListFields, CancellationToken) {#listmessagesasync_14}

Перечисляет сообщения.

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(Pop3ListFields fields, 
    CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поля | Pop3ListFields | Поля, которые мы хотим получить |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

## Замечания

Обратите внимание, что сообщения, помеченные как удалённые, не отображаются в списке

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(Pop3ListFields, bool, MailQuery, CancellationToken) {#listmessagesasync_13}

Перечисляет сообщения.

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(Pop3ListFields fields, 
    bool closeTransaction, MailQuery query, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поля | Pop3ListFields | Поля, которые мы хотим получить |
| closeTransaction | Boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |
| query | MailQuery | Объект [`MailQuery`](../../../aspose.email.tools.search/mailquery/). |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)


