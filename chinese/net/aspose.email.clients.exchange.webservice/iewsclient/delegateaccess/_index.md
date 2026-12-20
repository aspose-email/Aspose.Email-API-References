---
title: "IEWSClient.DelegateAccess"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。将对主邮箱的访问委派给指定用户"
type: docs
weight: 570
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/delegateaccess/
---
## DelegateAccess(string, ExchangeDelegateFolderPermissionLevel, string) {#delegateaccess_2}

将对主要邮箱的访问委派给指定的用户。

```csharp
public void DelegateAccess(string delegateSmtpAddress, 
    ExchangeDelegateFolderPermissionLevel permissionLevel, string mailbox)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| delegateSmtpAddress | 字符串 | 用户的主要 SMTP 地址。 |
| permissionLevel | ExchangeDelegateFolderPermissionLevel | 授予用户在所有文件夹上的权限级别。 |
| mailbox | 字符串 | 用于授予访问权限的邮箱。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *delegateSmtpAddress* 或 *mailbox* 为 `null` 或 `empty`。 |

### 另请参见

* enum [ExchangeDelegateFolderPermissionLevel](../../exchangedelegatefolderpermissionlevel/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## DelegateAccess(ExchangeDelegateUser, string) {#delegateaccess}

将对指定邮箱的访问委派给指定用户。

```csharp
public void DelegateAccess(ExchangeDelegateUser delegateUser, string mailbox)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| delegateUser | ExchangeDelegateUser | 包含用户信息和委托设置的[`ExchangeDelegateUser`](../../exchangedelegateuser/)。 |
| mailbox | 字符串 | 用于授予访问权限的邮箱。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *delegateUser* 为 null。 |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *mailbox* 为 `null` 或 `empty`。 |

### 另请参见

* class [ExchangeDelegateUser](../../exchangedelegateuser/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## DelegateAccess(ExchangeDelegateUserCollection, string) {#delegateaccess_1}

将对邮箱的访问委派给指定用户。

```csharp
public void DelegateAccess(ExchangeDelegateUserCollection delegateUsers, string mailbox)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| delegateUsers | ExchangeDelegateUserCollection | 包含用户信息和委托设置的[`ExchangeDelegateUserCollection`](../../exchangedelegateusercollection/)。 |
| mailbox | 字符串 | 用于授予访问权限的邮箱。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *delegateUsers* 为 `null`。 |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *mailbox* 为 `null` 或 `empty`。 |

### 另请参见

* class [ExchangeDelegateUserCollection](../../exchangedelegateusercollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


