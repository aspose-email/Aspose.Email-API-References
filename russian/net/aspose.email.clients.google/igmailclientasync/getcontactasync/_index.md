---
title: "IGmailClientAsync.GetContactAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGmailClientAsync. Асинхронно получает контакт по его объекту."
type: docs
weight: 270
url: /ru/net/aspose.email.clients.google/igmailclientasync/getcontactasync/
---
## GetContactAsync(Contact, CancellationToken) {#getcontactasync}

Асинхронно извлекает контакт по его объекту.

```csharp
public Task<Contact> GetContactAsync(Contact contact, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| контакт | Контакт | Объект контакта. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит [`Contact`](../../../aspose.email.personalinfo/contact/).

### См. также

* class [Contact](../../../aspose.email.personalinfo/contact/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)

---

## GetContactAsync(string, CancellationToken) {#getcontactasync_1}

Асинхронно извлекает контакт по его URI.

```csharp
public Task<Contact> GetContactAsync(string contactUri, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| contactUri | String | URI контакта. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит [`Contact`](../../../aspose.email.personalinfo/contact/).

### См. также

* class [Contact](../../../aspose.email.personalinfo/contact/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


