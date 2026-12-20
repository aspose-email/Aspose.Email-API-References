---
title: "IEWClient.DelegateAccess"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWClient. Делегирует доступ к основному почтовому ящику указанному пользователю"
type: docs
weight: 570
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/delegateaccess/
---
## DelegateAccess(string, ExchangeDelegateFolderPermissionLevel, string) {#delegateaccess_2}

Предоставляет доступ к основному почтовому ящику указанному пользователю.

```csharp
public void DelegateAccess(string delegateSmtpAddress, 
    ExchangeDelegateFolderPermissionLevel permissionLevel, string mailbox)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| delegateSmtpAddress | String | Основной SMTP-адрес пользователя. |
| `permissionLevel` | ExchangeDelegateFolderPermissionLevel | Уровень разрешения, предоставляемый пользователю на всех папках. |
| почтовый ящик | String | Почтовый ящик, для которого предоставляется доступ. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *delegateSmtpAddress* или *mailbox* равно `null` или `empty`. |

### См. также

* enum [ExchangeDelegateFolderPermissionLevel](../../exchangedelegatefolderpermissionlevel/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## DelegateAccess(ExchangeDelegateUser, string) {#delegateaccess}

Предоставляет доступ к указанному почтовому ящику указанному пользователю.

```csharp
public void DelegateAccess(ExchangeDelegateUser delegateUser, string mailbox)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| delegateUser | ExchangeDelegateUser | Объект [`ExchangeDelegateUser`](../../exchangedelegateuser/), содержащий информацию о пользователе и настройки делегирования. |
| почтовый ящик | String | Почтовый ящик, для которого предоставляется доступ. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *delegateUser* равно null. |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *mailbox* равно `null` или `empty`. |

### См. также

* class [ExchangeDelegateUser](../../exchangedelegateuser/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## DelegateAccess(ExchangeDelegateUserCollection, string) {#delegateaccess_1}

Предоставляет доступ к почтовому ящику указанным пользователям.

```csharp
public void DelegateAccess(ExchangeDelegateUserCollection delegateUsers, string mailbox)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| delegateUsers | ExchangeDelegateUserCollection | Объект [`ExchangeDelegateUserCollection`](../../exchangedelegateusercollection/), содержащий информацию о пользователях и настройки делегирования. |
| почтовый ящик | String | Почтовый ящик, для которого предоставляется доступ. |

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


