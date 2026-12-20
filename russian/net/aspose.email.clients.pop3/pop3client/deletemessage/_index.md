---
title: "Pop3Client.DeleteMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод Pop3Client. Удаляет сообщение"
type: docs
weight: 70
url: /ru/net/aspose.email.clients.pop3/pop3client/deletemessage/
---
## DeleteMessage(IConnection, int) {#deletemessage}

Удаляет сообщение

```csharp
public void DeleteMessage(IConnection connection, int sequenceNumber)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| sequenceNumber | Int32 | Последовательный номер сообщения |

## Замечания

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE.

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(IConnection, string) {#deletemessage_1}

Удаляет сообщение

```csharp
public void DeleteMessage(IConnection connection, string uniqueId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| uniqueId | String | Уникальный идентификатор сообщения |

## Замечания

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE.

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(int) {#deletemessage_2}

Удаляет сообщение

```csharp
public void DeleteMessage(int sequenceNumber)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | Int32 | Последовательный номер сообщения |

## Замечания

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE.

### См. также

* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(string) {#deletemessage_3}

Удаляет сообщение

```csharp
public void DeleteMessage(string uniqueId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | String | Уникальный идентификатор сообщения |

## Замечания

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE.

### См. также

* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)


