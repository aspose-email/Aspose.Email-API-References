---
title: "IEWSClient.ResolveContacts"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Разрешает неоднозначные отображаемые имена почтовых ящиков. Обратите внимание, что максимальное количество возвращаемых контактов — 100. Это ограничение используемой команды Exchange"
type: docs
weight: 1370
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/resolvecontacts/
---
## ResolveContacts(string) {#resolvecontacts}

Разрешает неоднозначные отображаемые имена почтовых ящиков. Примечание: максимальное количество возвращаемых контактов — 100. Это ограничение используемой команды Exchange.

```csharp
public Contact[] ResolveContacts(string unresolvedEntry)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| unresolvedEntry | String | Имя контакта для разрешения. |

### Возвращаемое значение

Массив объектов [`Contact`](../../../aspose.email.personalinfo/contact/).

### См. также

* class [Contact](../../../aspose.email.personalinfo/contact/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ResolveContacts(string, ExchangeListContactsOptions) {#resolvecontacts_1}

Разрешает неоднозначные адреса электронной почты и отображаемые имена Примечание: максимальное количество возвращаемых контактов — 100. Это ограничение используемой операции EWS.

```csharp
public Contact[] ResolveContacts(string unresolvedEntry, ExchangeListContactsOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| unresolvedEntry | String | Имя контакта для разрешения |
| options | ExchangeListContactsOptions | Перечисляет параметры списка контактов |

### Возвращаемое значение

Контакты, представляющие информацию о контактах

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *unresolvedEntry* равно `null` или `empty` |

### См. также

* class [Contact](../../../aspose.email.personalinfo/contact/)
* enum [ExchangeListContactsOptions](../../exchangelistcontactsoptions/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


