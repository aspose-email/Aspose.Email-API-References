---
title: "ImapClient.SetQuotaAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ImapClient. Устанавливает информацию о квоте"
type: docs
weight: 1150
url: /ru/net/aspose.email.clients.imap/imapclient/setquotaasync/
---
## SetQuotaAsync(IConnection, string, string, int) {#setquotaasync}

Устанавливает информацию о квоте

```csharp
public Task<ImapQuota[]> SetQuotaAsync(IConnection connection, string quotaRootName, 
    string resourceName, int resourceLimit)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| quotaRootName | String | имя корневой квоты |
| resourceName | String | имя ресурса |
| resourceLimit | Int32 | лимит ресурса |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapQuota](../../imapquota/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## SetQuotaAsync(string, string, int) {#setquotaasync_2}

Устанавливает информацию о квоте

```csharp
public Task<ImapQuota[]> SetQuotaAsync(string quotaRootName, string resourceName, int resourceLimit)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| quotaRootName | String | имя корневой квоты |
| resourceName | String | имя ресурса |
| resourceLimit | Int32 | лимит ресурса |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapQuota](../../imapquota/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## SetQuotaAsync(IConnection, string, string, int, CancellationToken) {#setquotaasync_1}

Устанавливает информацию о квоте

```csharp
public Task<ImapQuota[]> SetQuotaAsync(IConnection connection, string quotaRootName, 
    string resourceName, int resourceLimit, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| quotaRootName | String | имя корневой квоты |
| resourceName | String | имя ресурса |
| resourceLimit | Int32 | лимит ресурса |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapQuota](../../imapquota/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## SetQuotaAsync(string, string, int, CancellationToken) {#setquotaasync_3}

Устанавливает информацию о квоте

```csharp
public Task<ImapQuota[]> SetQuotaAsync(string quotaRootName, string resourceName, 
    int resourceLimit, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| quotaRootName | String | имя корневой квоты |
| resourceName | String | имя ресурса |
| resourceLimit | Int32 | лимит ресурса |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapQuota](../../imapquota/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


