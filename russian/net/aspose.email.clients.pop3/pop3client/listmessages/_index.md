---
title: "Pop3Client.ListMessages"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод Pop3Client. Перечисляет сообщения. Получает информацию для каждого сообщения"
type: docs
weight: 290
url: /ru/net/aspose.email.clients.pop3/pop3client/listmessages/
---
## ListMessages(IEnumerable&lt;string&gt;) {#listmessages_13}

Список сообщений. Получает информацию для каждого сообщения

```csharp
public Pop3MessageInfoCollection ListMessages(IEnumerable<string> uniqueIdLst)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueIdLst | IEnumerable`1 | Список UniqueId для [`Pop3MessageInfo`](../../pop3messageinfo/) для получения с сервера. |

### Возвращаемое значение

Pop3MessageInfoCollection

## Замечания

Обратите внимание, что сообщения, помеченные как удалённые, не отображаются в списке

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IEnumerable&lt;int&gt;) {#listmessages_12}

Список сообщений. Получает информацию для каждого сообщения

```csharp
public Pop3MessageInfoCollection ListMessages(IEnumerable<int> sequenceNumberLst)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumberLst | IEnumerable`1 | Список sequenceNumber для [`Pop3MessageInfo`](../../pop3messageinfo/) для получения с сервера. |

### Возвращаемое значение

Pop3MessageInfoCollection

## Замечания

Обратите внимание, что сообщения, помеченные как удалённые, не отображаются в списке

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, IEnumerable&lt;string&gt;) {#listmessages_7}

Список сообщений. Получает информацию для каждого сообщения

```csharp
public Pop3MessageInfoCollection ListMessages(IConnection connection, 
    IEnumerable<string> uniqueIdLst)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| uniqueIdLst | IEnumerable`1 | Список UniqueId для [`Pop3MessageInfo`](../../pop3messageinfo/) для получения с сервера. |

### Возвращаемое значение

Pop3MessageInfoCollection

## Замечания

Обратите внимание, что сообщения, помеченные как удалённые, не отображаются в списке

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, IEnumerable&lt;int&gt;) {#listmessages_6}

Список сообщений. Получает информацию для каждого сообщения

```csharp
public Pop3MessageInfoCollection ListMessages(IConnection connection, 
    IEnumerable<int> sequenceNumberLst)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| sequenceNumberLst | IEnumerable`1 | Список sequenceNumber для [`Pop3MessageInfo`](../../pop3messageinfo/) для получения с сервера. |

### Возвращаемое значение

Pop3MessageInfoCollection

## Замечания

Обратите внимание, что сообщения, помеченные как удалённые, не отображаются в списке

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection) {#listmessages_1}

Список сообщений. Получает информацию для каждого сообщения

```csharp
public Pop3MessageInfoCollection ListMessages(IConnection connection)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |

### Возвращаемое значение

Pop3MessageInfoCollection

## Замечания

Обратите внимание, что сообщения, помеченные как удалённые, не отображаются в списке

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, bool) {#listmessages_5}

Список сообщений. Получает информацию для каждого сообщения

```csharp
public Pop3MessageInfoCollection ListMessages(IConnection connection, bool closeTransaction)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| closeTransaction | Boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |

### Возвращаемое значение

Pop3MessageInfoCollection

## Замечания

Обратите внимание, что сообщения, помеченные как удалённые, не отображаются в списке

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(IConnection, MailQuery) {#listmessages_4}

Перечисляет сообщения.

```csharp
public Pop3MessageInfoCollection ListMessages(IConnection connection, MailQuery query)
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

## ListMessages(IConnection, Pop3ListFields) {#listmessages_2}

Перечисляет сообщения.

```csharp
public Pop3MessageInfoCollection ListMessages(IConnection connection, Pop3ListFields fields)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| поля | Pop3ListFields | Поля, которые мы хотим получить |

### Возвращаемое значение

Pop3MessageInfoCollection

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

## ListMessages(IConnection, Pop3ListFields, bool, MailQuery) {#listmessages_3}

Перечисляет сообщения.

```csharp
public Pop3MessageInfoCollection ListMessages(IConnection connection, Pop3ListFields fields, 
    bool closeTransaction, MailQuery query)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| поля | Pop3ListFields | Поля, которые мы хотим получить |
| closeTransaction | Boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |
| query | MailQuery | Объект [`MailQuery`](../../../aspose.email.tools.search/mailquery/). |

### Возвращаемое значение

Pop3MessageInfoCollection

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages() {#listmessages}

Список сообщений. Получает информацию для каждого сообщения

```csharp
public Pop3MessageInfoCollection ListMessages()
```

### Возвращаемое значение

Pop3MessageInfoCollection

## Замечания

Обратите внимание, что сообщения, помеченные как удалённые, не отображаются в списке

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(bool) {#listmessages_11}

Список сообщений. Получает информацию для каждого сообщения

```csharp
public Pop3MessageInfoCollection ListMessages(bool closeTransaction)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| closeTransaction | Boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |

### Возвращаемое значение

Pop3MessageInfoCollection

## Замечания

Обратите внимание, что сообщения, помеченные как удалённые, не отображаются в списке

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(MailQuery) {#listmessages_10}

Перечисляет сообщения.

```csharp
public Pop3MessageInfoCollection ListMessages(MailQuery query)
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

## ListMessages(Pop3ListFields) {#listmessages_8}

Перечисляет сообщения.

```csharp
public Pop3MessageInfoCollection ListMessages(Pop3ListFields fields)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поля | Pop3ListFields | Поля, которые мы хотим получить |

### Возвращаемое значение

Pop3MessageInfoCollection

## Замечания

Обратите внимание, что сообщения, помеченные как удалённые, не отображаются в списке

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(Pop3ListFields, bool, MailQuery) {#listmessages_9}

Перечисляет сообщения.

```csharp
public Pop3MessageInfoCollection ListMessages(Pop3ListFields fields, bool closeTransaction, 
    MailQuery query)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поля | Pop3ListFields | Поля, которые мы хотим получить |
| closeTransaction | Boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |
| query | MailQuery | Объект [`MailQuery`](../../../aspose.email.tools.search/mailquery/). |

### Возвращаемое значение

Pop3MessageInfoCollection

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)


