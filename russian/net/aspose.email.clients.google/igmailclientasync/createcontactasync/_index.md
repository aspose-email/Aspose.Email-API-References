---
title: "IGmailClientAsync.CreateContactAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGmailClientAsync. Асинхронно создает контакт, используя адрес электронной почты по умолчанию"
type: docs
weight: 60
url: /ru/net/aspose.email.clients.google/igmailclientasync/createcontactasync/
---
## CreateContactAsync(Contact, CancellationToken) {#createcontactasync_1}

Асинхронно создает контакт, используя адрес электронной почты по умолчанию.

```csharp
public Task<string> CreateContactAsync(Contact contact, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| контакт | Контакт | Контакт для создания. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит URI контакта.

### См. также

* class [Contact](../../../aspose.email.personalinfo/contact/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)

---

## CreateContactAsync(Contact, string, CancellationToken) {#createcontactasync}

Асинхронно создает контакт с указанным адресом электронной почты.

```csharp
public Task<string> CreateContactAsync(Contact contact, string emailAddress, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| контакт | Контакт | Контакт для создания. |
| emailAddress | String | Адрес электронной почты для использования. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит URI контакта.

### См. также

* class [Contact](../../../aspose.email.personalinfo/contact/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


