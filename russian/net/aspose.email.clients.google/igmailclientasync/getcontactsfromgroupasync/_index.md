---
title: "IGmailClientAsync.GetContactsFromGroupAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGmailClientAsync. Асинхронно получает контакты из группы контактов"
type: docs
weight: 280
url: /ru/net/aspose.email.clients.google/igmailclientasync/getcontactsfromgroupasync/
---
## GetContactsFromGroupAsync(GoogleContactGroup, CancellationToken) {#getcontactsfromgroupasync}

Асинхронно извлекает контакты из группы контактов.

```csharp
public Task<Contact[]> GetContactsFromGroupAsync(GoogleContactGroup contactGroup, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| contactGroup | GoogleContactGroup | Группа контактов. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит массив [`Contact`](../../../aspose.email.personalinfo/contact/).

### См. также

* class [Contact](../../../aspose.email.personalinfo/contact/)
* class [GoogleContactGroup](../../googlecontactgroup/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)

---

## GetContactsFromGroupAsync(string, CancellationToken) {#getcontactsfromgroupasync_1}

Асинхронно извлекает контакты из группы контактов по идентификатору группы.

```csharp
public Task<Contact[]> GetContactsFromGroupAsync(string groupId, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| groupId | String | Идентификатор группы. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит массив [`Contact`](../../../aspose.email.personalinfo/contact/).

### См. также

* class [Contact](../../../aspose.email.personalinfo/contact/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


