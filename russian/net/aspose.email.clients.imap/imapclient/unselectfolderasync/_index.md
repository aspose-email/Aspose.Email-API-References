---
title: "ImapClient.UnselectFolderAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ImapClient. Окончательно удаляет все сообщения, помеченные как удалённые, из текущей выбранной папки и снимает состояние selectedstate для этой папки"
type: docs
weight: 1270
url: /ru/net/aspose.email.clients.imap/imapclient/unselectfolderasync/
---
## UnselectFolderAsync(IConnection) {#unselectfolderasync_1}

Окончательно удаляет все сообщения, помеченные как удалённые, из текущей выбранной папки и снимает состояние выбранности с этой папки.

```csharp
public Task UnselectFolderAsync(IConnection connection)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## UnselectFolderAsync() {#unselectfolderasync}

Окончательно удаляет все сообщения, помеченные как удалённые, из текущей выбранной папки и снимает состояние выбранности с этой папки.

```csharp
public Task UnselectFolderAsync()
```

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## UnselectFolderAsync(IConnection, bool) {#unselectfolderasync_2}

Снимает выделение с папок, которые в данный момент выбраны. Если свойство doNotExpunge установлено в true, все сообщения, помеченные как удалённые, удаляются, иначе удаление отменяется. Обратите внимание, эта операция работает только в случае, если сервер поддерживает RFC3691. Подробнее https://tools.ietf.org/html/rfc3691

```csharp
public Task UnselectFolderAsync(IConnection connection, bool doNotExpunge)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| doNotExpunge | Boolean | Указывает, следует ли удалять сообщения, помеченные как удалённые. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## UnselectFolderAsync(bool) {#unselectfolderasync_5}

Снимает выделение с папок, которые в данный момент выбраны. Если свойство doNotExpunge установлено в true, все сообщения, помеченные как удалённые, удаляются, иначе удаление отменяется. Обратите внимание, эта операция работает только в случае, если сервер поддерживает RFC3691. Подробнее https://tools.ietf.org/html/rfc3691

```csharp
public Task UnselectFolderAsync(bool doNotExpunge)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| doNotExpunge | Boolean | Указывает, следует ли удалять сообщения, помеченные как удалённые. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## UnselectFolderAsync(IConnection, CancellationToken) {#unselectfolderasync_4}

Окончательно удаляет все сообщения, помеченные как удалённые, из текущей выбранной папки и снимает состояние выбранности с этой папки.

```csharp
public Task UnselectFolderAsync(IConnection connection, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## UnselectFolderAsync(CancellationToken) {#unselectfolderasync_7}

Окончательно удаляет все сообщения, помеченные как удалённые, из текущей выбранной папки и снимает состояние выбранности с этой папки.

```csharp
public Task UnselectFolderAsync(CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## UnselectFolderAsync(IConnection, bool, CancellationToken) {#unselectfolderasync_3}

Снимает выделение с папок, которые в данный момент выбраны. Если свойство doNotExpunge установлено в true, все сообщения, помеченные как удалённые, удаляются, иначе удаление отменяется. Обратите внимание, эта операция работает только в случае, если сервер поддерживает RFC3691. Подробнее https://tools.ietf.org/html/rfc3691

```csharp
public Task UnselectFolderAsync(IConnection connection, bool doNotExpunge, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| doNotExpunge | Boolean | Указывает, следует ли удалять сообщения, помеченные как удалённые. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## UnselectFolderAsync(bool, CancellationToken) {#unselectfolderasync_6}

Снимает выделение с папок, которые в данный момент выбраны. Если свойство doNotExpunge установлено в true, все сообщения, помеченные как удалённые, удаляются, иначе удаление отменяется. Обратите внимание, эта операция работает только в случае, если сервер поддерживает RFC3691. Подробнее https://tools.ietf.org/html/rfc3691

```csharp
public Task UnselectFolderAsync(bool doNotExpunge, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| doNotExpunge | Boolean | Указывает, следует ли удалять сообщения, помеченные как удалённые. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


