---
title: "IGmailClient.DeleteMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGmailClient. Перемещает указанное сообщение в корзину, если moveToTrash истинно, или безвозвратно удаляет его, если ложно"
type: docs
weight: 160
url: /ru/net/aspose.email.clients.google/igmailclient/deletemessage/
---
## DeleteMessage(string, bool) {#deletemessage_1}

Перемещает указанное сообщение в корзину, если moveToTrash истинно, или безвозвратно удаляет, если ложно.

```csharp
public void DeleteMessage(string id, bool moveToTrash)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | String | Идентификатор сообщения для перемещения в корзину или удаления. |
| moveToTrash | Boolean | Перемещает указанное сообщение в корзину, если true, или безвозвратно удаляет, если false. |

### См. также

* interface [IGmailClient](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(string) {#deletemessage}

Немедленно и безвозвратно удаляет указанное сообщение. Эта операция не может быть отменена. Предпочтительно переопределить метод DeleteMessage с параметром moveToTrash.

```csharp
public void DeleteMessage(string id)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | String | Идентификатор сообщения для удаления. |

### См. также

* interface [IGmailClient](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclient/)
* assembly [Aspose.Email](../../../)


