---
title: "ImapClient.SetQuota"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ImapClient. Устанавливает информацию о квоте"
type: docs
weight: 1140
url: /ru/net/aspose.email.clients.imap/imapclient/setquota/
---
## SetQuota(IConnection, string, string, int) {#setquota}

Устанавливает информацию о квоте

```csharp
public ImapQuota[] SetQuota(IConnection connection, string quotaRootName, string resourceName, 
    int resourceLimit)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| quotaRootName | String | имя корневой квоты |
| resourceName | String | имя ресурса |
| resourceLimit | Int32 | лимит ресурса |

### Возвращаемое значение

Информация о квоте

### См. также

* class [ImapQuota](../../imapquota/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## SetQuota(string, string, int) {#setquota_1}

Устанавливает информацию о квоте

```csharp
public ImapQuota[] SetQuota(string quotaRootName, string resourceName, int resourceLimit)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| quotaRootName | String | имя корневой квоты |
| resourceName | String | имя ресурса |
| resourceLimit | Int32 | лимит ресурса |

### Возвращаемое значение

Информация о квоте

### См. также

* class [ImapQuota](../../imapquota/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


