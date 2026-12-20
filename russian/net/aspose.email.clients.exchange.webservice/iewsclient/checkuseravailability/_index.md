---
title: "IEWSClient.CheckUserAvailability"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Проверяет доступность пользователя в указанном временном окне"
type: docs
weight: 420
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/checkuseravailability/
---
## CheckUserAvailability(string, DateRange) {#checkuseravailability}

Проверяет доступность пользователя в указанном временном интервале.

```csharp
public ExchangeUserAvailability CheckUserAvailability(string user, DateRange timeWindow)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| пользователь | String | SMTP‑адрес пользователя. |
| timeWindow | DateRange | Временной интервал доступности запрашиваемого пользователя. |

### Возвращаемое значение

[`ExchangeUserAvailability`](../../exchangeuseravailability/) containing user availability information.

### См. также

* class [ExchangeUserAvailability](../../exchangeuseravailability/)
* class [DateRange](../../daterange/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## CheckUserAvailability(StringCollection, DateRange) {#checkuseravailability_1}

Проверяет доступность пользователей в указанном временном интервале.

```csharp
public ExchangeUserAvailabilityCollection CheckUserAvailability(StringCollection users, 
    DateRange timeWindow)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| пользователи | StringCollection | SMTP‑адреса пользователей. |
| timeWindow | DateRange | Временной интервал доступности запрашиваемого пользователя. |

### Возвращаемое значение

[`ExchangeUserAvailabilityCollection`](../../exchangeuseravailabilitycollection/) containing the users availability informaiton.

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *timeWindow* или *users* равно `null`. |

### См. также

* class [ExchangeUserAvailabilityCollection](../../exchangeuseravailabilitycollection/)
* class [DateRange](../../daterange/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


