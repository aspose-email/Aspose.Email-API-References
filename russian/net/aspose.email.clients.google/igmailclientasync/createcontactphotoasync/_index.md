---
title: "IGmailClientAsync.CreateContactPhotoAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGmailClientAsync. Асинхронно создаёт фотографию контакта."
type: docs
weight: 70
url: /ru/net/aspose.email.clients.google/igmailclientasync/createcontactphotoasync/
---
## IGmailClientAsync.CreateContactPhotoAsync method

Асинхронно создает фотографию контакта.

```csharp
public Task<ContactPhoto> CreateContactPhotoAsync(Contact contact, byte[] imageData, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| контакт | Контакт | Контакт, с которым будет связана фотография. |
| imageData | Byte[] | Данные изображения для фотографии. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит созданный [`ContactPhoto`](../../../aspose.email.personalinfo/contactphoto/).

### См. также

* class [ContactPhoto](../../../aspose.email.personalinfo/contactphoto/)
* class [Contact](../../../aspose.email.personalinfo/contact/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


