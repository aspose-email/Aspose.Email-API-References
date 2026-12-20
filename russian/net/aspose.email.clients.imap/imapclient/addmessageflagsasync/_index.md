---
title: "ImapClient.AddMessageFlagsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ImapClient. Добавляет флаги сообщения"
type: docs
weight: 360
url: /ru/net/aspose.email.clients.imap/imapclient/addmessageflagsasync/
---
## AddMessageFlagsAsync(int, int, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_35}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(int startSequence, int endSequence, ImapMessageFlags flags, 
    CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| startSequence | Int32 | Начальный номер последовательности списка сообщений |
| endSequence | Int32 | Конечный номер последовательности списка сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно удалить |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, string, string, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_27}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IConnection connection, string startUid, string endUid, 
    ImapMessageFlags flags, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| startUid | String | Начальный UID списка сообщений |
| endUid | String | Конечный UID списка сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, int, int, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_7}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IConnection connection, int startSequence, int endSequence, 
    ImapMessageFlags flags, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| startSequence | Int32 | Начальный номер последовательности списка сообщений |
| endSequence | Int32 | Конечный номер последовательности списка сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно удалить |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(string, string, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_54}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(string startUid, string endUid, ImapMessageFlags flags, 
    long modificationSequence, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| startUid | String | Начальный UID списка сообщений |
| endUid | String | Конечный UID списка сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(int, int, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_34}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(int startSequence, int endSequence, ImapMessageFlags flags, 
    long modificationSequence, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| startSequence | Int32 | Начальный номер последовательности списка сообщений |
| endSequence | Int32 | Конечный номер последовательности списка сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно удалить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, string, string, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_26}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IConnection connection, string startUid, string endUid, 
    ImapMessageFlags flags, long modificationSequence, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| startUid | String | Начальный UID списка сообщений |
| endUid | String | Конечный UID списка сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, int, int, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_6}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IConnection connection, int startSequence, int endSequence, 
    ImapMessageFlags flags, long modificationSequence, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| startSequence | Int32 | Начальный номер последовательности списка сообщений |
| endSequence | Int32 | Конечный номер последовательности списка сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно удалить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IEnumerable&lt;string&gt;, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_47}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IEnumerable<string> uidSet, ImapMessageFlags flags, 
    CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| uidSet | IEnumerable`1 | Набор UID для сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IEnumerable&lt;int&gt;, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_43}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IEnumerable<int> sequenceSet, ImapMessageFlags flags, 
    CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceSet | IEnumerable`1 | Набор номеров последовательностей для сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно удалить |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, IEnumerable&lt;string&gt;, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_19}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IConnection connection, IEnumerable<string> uidSet, 
    ImapMessageFlags flags, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| uidSet | IEnumerable`1 | Набор UID для сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, IEnumerable&lt;int&gt;, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_15}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IConnection connection, IEnumerable<int> sequenceSet, 
    ImapMessageFlags flags, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| sequenceSet | IEnumerable`1 | Набор номеров последовательностей для сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно удалить |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IEnumerable&lt;string&gt;, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_46}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IEnumerable<string> uidSet, ImapMessageFlags flags, 
    long modificationSequence, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| uidSet | IEnumerable`1 | Набор UID для сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IEnumerable&lt;int&gt;, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_42}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IEnumerable<int> sequenceSet, ImapMessageFlags flags, 
    long modificationSequence, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceSet | IEnumerable`1 | Набор номеров последовательностей для сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно удалить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, IEnumerable&lt;string&gt;, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_18}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IConnection connection, IEnumerable<string> uidSet, 
    ImapMessageFlags flags, long modificationSequence, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| uidSet | IEnumerable`1 | Набор UID для сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, IEnumerable&lt;int&gt;, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_14}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IConnection connection, IEnumerable<int> sequenceSet, 
    ImapMessageFlags flags, long modificationSequence, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| sequenceSet | IEnumerable`1 | Набор номеров последовательностей для сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно удалить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IEnumerable&lt;ImapMessageInfo&gt;, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_39}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IEnumerable<ImapMessageInfo> messageInfoSet, 
    ImapMessageFlags flags, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | Набор ImapMessageInfo |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, IEnumerable&lt;ImapMessageInfo&gt;, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_11}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IConnection connection, 
    IEnumerable<ImapMessageInfo> messageInfoSet, ImapMessageFlags flags, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| messageInfoSet | IEnumerable`1 | Набор ImapMessageInfo |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IEnumerable&lt;ImapMessageInfo&gt;, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_38}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IEnumerable<ImapMessageInfo> messageInfoSet, 
    ImapMessageFlags flags, long modificationSequence, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | Набор ImapMessageInfo |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, IEnumerable&lt;ImapMessageInfo&gt;, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_10}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IConnection connection, 
    IEnumerable<ImapMessageInfo> messageInfoSet, ImapMessageFlags flags, long modificationSequence, 
    CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| messageInfoSet | IEnumerable`1 | Набор ImapMessageInfo |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, int, ImapMessageFlags) {#addmessageflagsasync}

Добавляет флаги к сообщению

```csharp
public Task AddMessageFlagsAsync(IConnection connection, int sequenceNumber, ImapMessageFlags flags)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| sequenceNumber | Int32 | Последовательный номер сообщения |
| флаги | ImapMessageFlags | Флаги, которые нужно добавить |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, string, ImapMessageFlags) {#addmessageflagsasync_20}

Добавляет флаги к сообщению

```csharp
public Task AddMessageFlagsAsync(IConnection connection, string uniqueId, ImapMessageFlags flags)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| uniqueId | String | Уникальный идентификатор сообщения |
| флаги | ImapMessageFlags | Флаги, которые нужно добавить |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(int, ImapMessageFlags) {#addmessageflagsasync_28}

Добавляет флаги к сообщению

```csharp
public Task AddMessageFlagsAsync(int sequenceNumber, ImapMessageFlags flags)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | Int32 | Последовательный номер сообщения |
| флаги | ImapMessageFlags | Флаги, которые нужно добавить |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(string, ImapMessageFlags) {#addmessageflagsasync_48}

Добавляет флаги к сообщению

```csharp
public Task AddMessageFlagsAsync(string uniqueId, ImapMessageFlags flags)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | String | Уникальный идентификатор сообщения |
| флаги | ImapMessageFlags | Флаги, которые нужно добавить |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, int, ImapMessageFlags, long) {#addmessageflagsasync_1}

Добавляет флаги к сообщению

```csharp
public Task AddMessageFlagsAsync(IConnection connection, int sequenceNumber, 
    ImapMessageFlags flags, long modificationSequence)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| sequenceNumber | Int32 | Последовательный номер сообщения |
| флаги | ImapMessageFlags | Флаги, которые нужно добавить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, string, ImapMessageFlags, long) {#addmessageflagsasync_21}

Добавляет флаги к сообщению

```csharp
public Task AddMessageFlagsAsync(IConnection connection, string uniqueId, ImapMessageFlags flags, 
    long modificationSequence)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| uniqueId | String | Уникальный идентификатор сообщения |
| флаги | ImapMessageFlags | Флаги, которые нужно добавить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(int, ImapMessageFlags, long) {#addmessageflagsasync_29}

Добавляет флаги к сообщению

```csharp
public Task AddMessageFlagsAsync(int sequenceNumber, ImapMessageFlags flags, 
    long modificationSequence)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | Int32 | Последовательный номер сообщения |
| флаги | ImapMessageFlags | Флаги, которые нужно добавить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(string, ImapMessageFlags, long) {#addmessageflagsasync_49}

Добавляет флаги к сообщению

```csharp
public Task AddMessageFlagsAsync(string uniqueId, ImapMessageFlags flags, long modificationSequence)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | String | Уникальный идентификатор сообщения |
| флаги | ImapMessageFlags | Флаги, которые нужно добавить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(string, string, ImapMessageFlags) {#addmessageflagsasync_52}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(string startUid, string endUid, ImapMessageFlags flags)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| startUid | String | Начальный UID списка сообщений |
| endUid | String | Конечный UID списка сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(int, int, ImapMessageFlags) {#addmessageflagsasync_32}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(int startSequence, int endSequence, ImapMessageFlags flags)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| startSequence | Int32 | Начальный номер последовательности списка сообщений |
| endSequence | Int32 | Конечный номер последовательности списка сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно удалить |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, string, string, ImapMessageFlags) {#addmessageflagsasync_24}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IConnection connection, string startUid, string endUid, 
    ImapMessageFlags flags)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| startUid | String | Начальный UID списка сообщений |
| endUid | String | Конечный UID списка сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, int, int, ImapMessageFlags) {#addmessageflagsasync_4}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IConnection connection, int startSequence, int endSequence, 
    ImapMessageFlags flags)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| startSequence | Int32 | Начальный номер последовательности списка сообщений |
| endSequence | Int32 | Конечный номер последовательности списка сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно удалить |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(string, string, ImapMessageFlags, long) {#addmessageflagsasync_53}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(string startUid, string endUid, ImapMessageFlags flags, 
    long modificationSequence)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| startUid | String | Начальный UID списка сообщений |
| endUid | String | Конечный UID списка сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(int, int, ImapMessageFlags, long) {#addmessageflagsasync_33}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(int startSequence, int endSequence, ImapMessageFlags flags, 
    long modificationSequence)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| startSequence | Int32 | Начальный номер последовательности списка сообщений |
| endSequence | Int32 | Конечный номер последовательности списка сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно удалить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, string, string, ImapMessageFlags, long) {#addmessageflagsasync_25}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IConnection connection, string startUid, string endUid, 
    ImapMessageFlags flags, long modificationSequence)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| startUid | String | Начальный UID списка сообщений |
| endUid | String | Конечный UID списка сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, int, int, ImapMessageFlags, long) {#addmessageflagsasync_5}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IConnection connection, int startSequence, int endSequence, 
    ImapMessageFlags flags, long modificationSequence)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| startSequence | Int32 | Начальный номер последовательности списка сообщений |
| endSequence | Int32 | Конечный номер последовательности списка сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно удалить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IEnumerable&lt;string&gt;, ImapMessageFlags) {#addmessageflagsasync_44}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IEnumerable<string> uidSet, ImapMessageFlags flags)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| uidSet | IEnumerable`1 | Набор UID для сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IEnumerable&lt;int&gt;, ImapMessageFlags) {#addmessageflagsasync_40}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IEnumerable<int> sequenceSet, ImapMessageFlags flags)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceSet | IEnumerable`1 | Набор номеров последовательностей для сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно удалить |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, IEnumerable&lt;string&gt;, ImapMessageFlags) {#addmessageflagsasync_16}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IConnection connection, IEnumerable<string> uidSet, 
    ImapMessageFlags flags)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| uidSet | IEnumerable`1 | Набор UID для сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, IEnumerable&lt;int&gt;, ImapMessageFlags) {#addmessageflagsasync_12}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IConnection connection, IEnumerable<int> sequenceSet, 
    ImapMessageFlags flags)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| sequenceSet | IEnumerable`1 | Набор номеров последовательностей для сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно удалить |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IEnumerable&lt;string&gt;, ImapMessageFlags, long) {#addmessageflagsasync_45}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IEnumerable<string> uidSet, ImapMessageFlags flags, 
    long modificationSequence)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| uidSet | IEnumerable`1 | Набор UID для сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IEnumerable&lt;int&gt;, ImapMessageFlags, long) {#addmessageflagsasync_41}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IEnumerable<int> sequenceSet, ImapMessageFlags flags, 
    long modificationSequence)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceSet | IEnumerable`1 | Набор номеров последовательностей для сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно удалить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, IEnumerable&lt;string&gt;, ImapMessageFlags, long) {#addmessageflagsasync_17}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IConnection connection, IEnumerable<string> uidSet, 
    ImapMessageFlags flags, long modificationSequence)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| uidSet | IEnumerable`1 | Набор UID для сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, IEnumerable&lt;int&gt;, ImapMessageFlags, long) {#addmessageflagsasync_13}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IConnection connection, IEnumerable<int> sequenceSet, 
    ImapMessageFlags flags, long modificationSequence)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| sequenceSet | IEnumerable`1 | Набор номеров последовательностей для сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно удалить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IEnumerable&lt;ImapMessageInfo&gt;, ImapMessageFlags) {#addmessageflagsasync_36}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IEnumerable<ImapMessageInfo> messageInfoSet, 
    ImapMessageFlags flags)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | Набор ImapMessageInfo |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, IEnumerable&lt;ImapMessageInfo&gt;, ImapMessageFlags) {#addmessageflagsasync_8}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IConnection connection, 
    IEnumerable<ImapMessageInfo> messageInfoSet, ImapMessageFlags flags)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| messageInfoSet | IEnumerable`1 | Набор ImapMessageInfo |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IEnumerable&lt;ImapMessageInfo&gt;, ImapMessageFlags, long) {#addmessageflagsasync_37}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IEnumerable<ImapMessageInfo> messageInfoSet, 
    ImapMessageFlags flags, long modificationSequence)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageInfoSet | IEnumerable`1 | Набор ImapMessageInfo |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, IEnumerable&lt;ImapMessageInfo&gt;, ImapMessageFlags, long) {#addmessageflagsasync_9}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(IConnection connection, 
    IEnumerable<ImapMessageInfo> messageInfoSet, ImapMessageFlags flags, long modificationSequence)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| messageInfoSet | IEnumerable`1 | Набор ImapMessageInfo |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageInfo](../../imapmessageinfo/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, int, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_3}

Добавляет флаги к сообщению

```csharp
public Task AddMessageFlagsAsync(IConnection connection, int sequenceNumber, 
    ImapMessageFlags flags, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| sequenceNumber | Int32 | Последовательный номер сообщения |
| флаги | ImapMessageFlags | Флаги, которые нужно добавить |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, string, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_23}

Добавляет флаги к сообщению

```csharp
public Task AddMessageFlagsAsync(IConnection connection, string uniqueId, ImapMessageFlags flags, 
    CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| uniqueId | String | Уникальный идентификатор сообщения |
| флаги | ImapMessageFlags | Флаги, которые нужно добавить |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(int, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_31}

Добавляет флаги к сообщению

```csharp
public Task AddMessageFlagsAsync(int sequenceNumber, ImapMessageFlags flags, 
    CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | Int32 | Последовательный номер сообщения |
| флаги | ImapMessageFlags | Флаги, которые нужно добавить |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(string, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_51}

Добавляет флаги к сообщению

```csharp
public Task AddMessageFlagsAsync(string uniqueId, ImapMessageFlags flags, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | String | Уникальный идентификатор сообщения |
| флаги | ImapMessageFlags | Флаги, которые нужно добавить |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, int, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_2}

Добавляет флаги к сообщению

```csharp
public Task AddMessageFlagsAsync(IConnection connection, int sequenceNumber, 
    ImapMessageFlags flags, long modificationSequence, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| sequenceNumber | Int32 | Последовательный номер сообщения |
| флаги | ImapMessageFlags | Флаги, которые нужно добавить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(IConnection, string, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_22}

Добавляет флаги к сообщению

```csharp
public Task AddMessageFlagsAsync(IConnection connection, string uniqueId, ImapMessageFlags flags, 
    long modificationSequence, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| uniqueId | String | Уникальный идентификатор сообщения |
| флаги | ImapMessageFlags | Флаги, которые нужно добавить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(int, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_30}

Добавляет флаги к сообщению

```csharp
public Task AddMessageFlagsAsync(int sequenceNumber, ImapMessageFlags flags, 
    long modificationSequence, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | Int32 | Последовательный номер сообщения |
| флаги | ImapMessageFlags | Флаги, которые нужно добавить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(string, ImapMessageFlags, long, CancellationToken) {#addmessageflagsasync_50}

Добавляет флаги к сообщению

```csharp
public Task AddMessageFlagsAsync(string uniqueId, ImapMessageFlags flags, 
    long modificationSequence, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | String | Уникальный идентификатор сообщения |
| флаги | ImapMessageFlags | Флаги, которые нужно добавить |
| modificationSequence | Int64 | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AddMessageFlagsAsync(string, string, ImapMessageFlags, CancellationToken) {#addmessageflagsasync_55}

Добавляет флаги сообщения

```csharp
public Task AddMessageFlagsAsync(string startUid, string endUid, ImapMessageFlags flags, 
    CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| startUid | String | Начальный UID списка сообщений |
| endUid | String | Конечный UID списка сообщений |
| флаги | ImapMessageFlags | Флаги, которые нужно изменить |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageFlags](../../imapmessageflags/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


