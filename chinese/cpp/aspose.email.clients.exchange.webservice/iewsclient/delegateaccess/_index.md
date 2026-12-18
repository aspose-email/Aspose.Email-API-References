---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::DelegateAccess 方法"
linktitle: "委托访问"
articleTitle: "委托访问"
second_title: "Aspose.Email for C++"
description: "将对指定邮箱的访问委派给指定用户。"
type: docs
weight: 230
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/delegateaccess/
---

## DelegateAccess (1 of 3) {#delegateaccess_1}

将对指定邮箱的访问委派给指定用户。

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
DelegateAccess(System::SharedPtr < ExchangeDelegateUser > delegateUser, System::String mailbox)
```

| 参数 | 描述 |
| --- | --- |
| delegateUser | 一个包含用户信息和委派设置的 ExchangeDelegateUser。 |
| 邮箱 | 一个用于授予访问权限的邮箱。 |

---

## DelegateAccess (2 of 3) {#delegateaccess_2}

将邮箱的访问权限委派给指定的用户。

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
DelegateAccess(System::SharedPtr < ExchangeDelegateUserCollection > delegateUsers, System::String mailbox)
```

| 参数 | 描述 |
| --- | --- |
| delegateUsers | 一个包含用户信息和委派设置的 ExchangeDelegateUserCollection。 |
| 邮箱 | 一个用于授予访问权限的邮箱。 |

---

## DelegateAccess (3 of 3) {#delegateaccess_3}

将主邮箱的访问权限委派给指定的用户。

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
DelegateAccess(System::String delegateSmtpAddress, ExchangeDelegateFolderPermissionLevel permissionLevel, System::String mailbox)
```

| 参数 | 描述 |
| --- | --- |
| delegateSmtpAddress | 用户的主 SMTP 地址。 |
| permissionLevel | 授予用户在所有文件夹上的权限级别。 |
| 邮箱 | 一个用于授予访问权限的邮箱。 |

