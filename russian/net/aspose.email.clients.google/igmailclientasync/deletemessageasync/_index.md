---
title: "IGmailClientAsync.DeleteMessageAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGmailClientAsync. Асинхронно удаляет сообщение по его идентификатору, перемещая его в корзину по умолчанию."
type: docs
weight: 170
url: /ru/net/aspose.email.clients.google/igmailclientasync/deletemessageasync/
---
## DeleteMessageAsync(string, CancellationToken) {#deletemessageasync_1}

Асинхронно удаляет сообщение по его идентификатору, перемещая его в корзину по умолчанию.

```csharp
public Task DeleteMessageAsync(string id, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | String | Идентификатор сообщения. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию.

### См. также

* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessageAsync(string, bool, CancellationToken) {#deletemessageasync}

Асинхронно удаляет сообщение по его идентификатору, с возможностью перемещения в корзину.

```csharp
public Task DeleteMessageAsync(string id, bool moveToTrash, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | String | Идентификатор сообщения. |
| moveToTrash | Boolean | Нужно ли переместить сообщение в корзину. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию.

### См. также

* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


