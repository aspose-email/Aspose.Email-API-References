---
title: "ImapClient.CopyMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ImapClient. Копирует сообщение"
type: docs
weight: 490
url: /ru/net/aspose.email.clients.imap/imapclient/copymessage/
---
## CopyMessage(IConnection, int, string) {#copymessage}

Копирует сообщение

```csharp
public string CopyMessage(IConnection connection, int sequenceNumber, string folderName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| sequenceNumber | Int32 | Последовательный номер сообщения |
| folderName | String | Имя папки, в которую будет скопировано сообщение |

### Возвращаемое значение

Если сервер поддерживает расширение UIDPLUS, возвращает уникальный идентификатор скопированного сообщения, иначе возвращает null. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## CopyMessage(IConnection, string, string) {#copymessage_1}

Копирует сообщение

```csharp
public string CopyMessage(IConnection connection, string uniqueId, string folderName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| uniqueId | String | UID сообщения |
| folderName | String | Имя папки, в которую будет скопировано сообщение |

### Возвращаемое значение

Если сервер поддерживает расширение UIDPLUS, возвращает уникальный идентификатор скопированного сообщения, иначе возвращает null. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## CopyMessage(int, string) {#copymessage_2}

Копирует сообщение

```csharp
public string CopyMessage(int sequenceNumber, string folderName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | Int32 | Последовательный номер сообщения |
| folderName | String | Имя папки, в которую будет скопировано сообщение |

### Возвращаемое значение

Если сервер поддерживает расширение UIDPLUS, возвращает уникальный идентификатор скопированного сообщения, иначе возвращает null. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

### См. также

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## CopyMessage(string, string) {#copymessage_3}

Копирует сообщение

```csharp
public string CopyMessage(string uniqueId, string folderName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | String | UID сообщения |
| folderName | String | Имя папки, в которую будет скопировано сообщение |

### Возвращаемое значение

Если сервер поддерживает расширение UIDPLUS, возвращает уникальный идентификатор скопированного сообщения, иначе возвращает null. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

### См. также

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


