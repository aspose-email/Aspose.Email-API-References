---
title: "ImapClient.UnselectFolder"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ImapClient. Окончательно удаляет все сообщения, помеченные как удалённые, из текущей выбранной папки и снимает состояние selectedstate для этой папки"
type: docs
weight: 1260
url: /ru/net/aspose.email.clients.imap/imapclient/unselectfolder/
---
## UnselectFolder(IConnection) {#unselectfolder_1}

Окончательно удаляет все сообщения, помеченные как удалённые, из текущей выбранной папки и снимает состояние выбранности с этой папки.

```csharp
public void UnselectFolder(IConnection connection)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## UnselectFolder() {#unselectfolder}

Окончательно удаляет все сообщения, помеченные как удалённые, из текущей выбранной папки и снимает состояние выбранности с этой папки.

```csharp
public void UnselectFolder()
```

### См. также

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## UnselectFolder(IConnection, bool) {#unselectfolder_2}

Снимает выделение с папок, которые в данный момент выбраны. Если свойство doNotExpunge установлено в true, все сообщения, помеченные как удалённые, удаляются, иначе удаление отменяется. Обратите внимание, эта операция работает только в случае, если сервер поддерживает RFC3691. Подробнее https://tools.ietf.org/html/rfc3691

```csharp
public void UnselectFolder(IConnection connection, bool doNotExpunge)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| doNotExpunge | Boolean | Указывает, следует ли удалять сообщения, помеченные как удалённые. |

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## UnselectFolder(bool) {#unselectfolder_3}

Снимает выделение с папок, которые в данный момент выбраны. Если свойство doNotExpunge установлено в true, все сообщения, помеченные как удалённые, удаляются, иначе удаление отменяется. Обратите внимание, эта операция работает только в случае, если сервер поддерживает RFC3691. Подробнее https://tools.ietf.org/html/rfc3691

```csharp
public void UnselectFolder(bool doNotExpunge)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| doNotExpunge | Boolean | Указывает, следует ли удалять сообщения, помеченные как удалённые. |

### См. также

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


