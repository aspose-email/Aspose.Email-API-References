---
title: "IEWSClient.CloseAccess"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Закрывает доступ к указанному почтовому ящику для указанного пользователя"
type: docs
weight: 430
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/closeaccess/
---
## CloseAccess(string, string) {#closeaccess_3}

Закрывает доступ к указанному почтовому ящику для указанного пользователя.

```csharp
public void CloseAccess(string delegateSmtpAddress, string mailbox)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| delegateSmtpAddress | String | Основной smtp‑адрес делегирующего пользователя. |
| почтовый ящик | String | Почтовый ящик. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *delegateSmtpAddress* или *mailbox* равно `null` или `empty`. |

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## CloseAccess(ExchangeFolderUserInfo, string) {#closeaccess}

Закрывает доступ к указанному почтовому ящику для указанного пользователя.

```csharp
public void CloseAccess(ExchangeFolderUserInfo userInfo, string mailbox)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| userInfo | ExchangeFolderUserInfo | Информация о пользователе. |
| почтовый ящик | String | Почтовый ящик. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *userInfo* равно `null`. |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *mailbox* равно `null` или `empty`. |

### См. также

* class [ExchangeFolderUserInfo](../../../aspose.email.clients.exchange/exchangefolderuserinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## CloseAccess(ExchangeDelegateUser, string) {#closeaccess_1}

Закрывает доступ к указанному почтовому ящику для указанного пользователя.

```csharp
public void CloseAccess(ExchangeDelegateUser delegateUser, string mailbox)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| delegateUser | ExchangeDelegateUser | Пользователь‑делегат. |
| почтовый ящик | String | Почтовый ящик. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *delegateUser* равно `null`. |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *mailbox* равно `null` или `empty`. |

### См. также

* class [ExchangeDelegateUser](../../exchangedelegateuser/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## CloseAccess(ExchangeDelegateUserCollection, string) {#closeaccess_2}

Закрывает доступ к указанному почтовому ящику для указанного пользователя.

```csharp
public void CloseAccess(ExchangeDelegateUserCollection delegateUsers, string mailbox)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| delegateUsers | ExchangeDelegateUserCollection | Пользователи‑делегаты. |
| почтовый ящик | String | Почтовый ящик. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *delegateUsers* равно `null`. |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *mailbox* равно `null` или `empty`. |

### См. также

* class [ExchangeDelegateUserCollection](../../exchangedelegateusercollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


