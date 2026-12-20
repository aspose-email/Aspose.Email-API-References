---
title: "IGmailClient.GetContactsFromGroup"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGmailClient. Получает контакты, принадлежащие указанной группе"
type: docs
weight: 250
url: /ru/net/aspose.email.clients.google/igmailclient/getcontactsfromgroup/
---
## IGmailClient.GetContactsFromGroup method

Получает контакты, принадлежащие указанной группе.

```csharp
public Contact[] GetContactsFromGroup(string groupId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| groupId | String | строка, представляющая идентификатор группы для контакта |

### Возвращаемое значение

Массив контактов

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *groupId* равен `null` или `empty`. |
| WebException | при сбое операции |

### См. также

* class [Contact](../../../aspose.email.personalinfo/contact/)
* interface [IGmailClient](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclient/)
* assembly [Aspose.Email](../../../)


