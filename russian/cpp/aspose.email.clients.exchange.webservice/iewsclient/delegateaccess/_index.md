---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::DelegateAccess метод"
linktitle: "DelegateAccess"
articleTitle: "DelegateAccess"
second_title: "Aspose.Email for C++"
description: "Делегирует доступ к указанному почтовому ящику указанному пользователю."
type: docs
weight: 230
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/delegateaccess/
---

## DelegateAccess (1 of 3) {#delegateaccess_1}

Делегирует доступ к указанному почтовому ящику указанному пользователю.

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
DelegateAccess(System::SharedPtr < ExchangeDelegateUser > delegateUser, System::String mailbox)
```

| Параметр | Описание |
| --- | --- |
| delegateUser | Объект ExchangeDelegateUser, содержащий информацию о пользователе и настройки делегирования. |
| почтовый ящик | Почтовый ящик, к которому предоставляется доступ. |

---

## DelegateAccess (2 of 3) {#delegateaccess_2}

Делегирует доступ к почтовому ящику указанным пользователям.

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
DelegateAccess(System::SharedPtr < ExchangeDelegateUserCollection > delegateUsers, System::String mailbox)
```

| Параметр | Описание |
| --- | --- |
| delegateUsers | Объект ExchangeDelegateUserCollection, содержащий информацию о пользователях и настройки делегирования. |
| почтовый ящик | Почтовый ящик, к которому предоставляется доступ. |

---

## DelegateAccess (3 of 3) {#delegateaccess_3}

Делегирует доступ к основному почтовому ящику указанному пользователю.

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
DelegateAccess(System::String delegateSmtpAddress, ExchangeDelegateFolderPermissionLevel permissionLevel, System::String mailbox)
```

| Параметр | Описание |
| --- | --- |
| delegateSmtpAddress | Основной SMTP-адрес пользователя. |
| permissionLevel | Уровень разрешения, предоставляемый пользователю на всех папках. |
| почтовый ящик | Почтовый ящик, к которому предоставляется доступ. |

