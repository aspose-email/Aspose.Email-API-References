---
title: "IEWSClient.FindPeople"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Находит контакты, расположенные в глобальном адресном списке GAL на сервере"
type: docs
weight: 860
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/findpeople/
---
## FindPeople(string, int) {#findpeople_1}

Находит контакты, расположенные в глобальном списке адресов (GAL) на сервере.

```csharp
public Contact[] FindPeople(string queryString, int maxNumberOfItems)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| queryString | String | Представляет критерии поиска контактов. |
| maxNumberOfItems | Int32 | Максимальное количество элементов. |

### Возвращаемое значение

Массив [`Contact`](../../../aspose.email.personalinfo/contact/), представляющий информацию о контакте

### См. также

* class [Contact](../../../aspose.email.personalinfo/contact/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## FindPeople(string, MailQuery, int) {#findpeople}

Находит контакты, расположенные в личном почтовом ящике указанного пользователя на сервере.

```csharp
public Contact[] FindPeople(string folderUri, MailQuery query, int maxNumberOfItems)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | String | URI папки. |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) представляет критерии поиска контактов. |
| maxNumberOfItems | Int32 | Максимальное количество элементов. |

### Возвращаемое значение

Массив [`Contact`](../../../aspose.email.personalinfo/contact/), представляющий информацию о контакте

### См. также

* class [Contact](../../../aspose.email.personalinfo/contact/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


