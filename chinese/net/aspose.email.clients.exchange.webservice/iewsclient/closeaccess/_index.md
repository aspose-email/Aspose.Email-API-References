---
title: "IEWSClient.CloseAccess"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。关闭对指定邮箱的指定用户的访问"
type: docs
weight: 430
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/closeaccess/
---
## CloseAccess(string, string) {#closeaccess_3}

关闭对指定用户的指定邮箱的访问。

```csharp
public void CloseAccess(string delegateSmtpAddress, string mailbox)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| delegateSmtpAddress | 字符串 | 委托用户的主要 SMTP 地址 |
| mailbox | 字符串 | 一个邮箱。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *delegateSmtpAddress* 或 *mailbox* 为 `null` 或 `empty`。 |

### 另请参见

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## CloseAccess(ExchangeFolderUserInfo, string) {#closeaccess}

关闭对指定用户的指定邮箱的访问。

```csharp
public void CloseAccess(ExchangeFolderUserInfo userInfo, string mailbox)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| userInfo | ExchangeFolderUserInfo | 用户信息。 |
| mailbox | 字符串 | 一个邮箱。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *userInfo* 为 `null`。 |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *mailbox* 为 `null` 或 `empty`。 |

### 另请参见

* class [ExchangeFolderUserInfo](../../../aspose.email.clients.exchange/exchangefolderuserinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## CloseAccess(ExchangeDelegateUser, string) {#closeaccess_1}

关闭对指定用户的指定邮箱的访问。

```csharp
public void CloseAccess(ExchangeDelegateUser delegateUser, string mailbox)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| delegateUser | ExchangeDelegateUser | 委托用户。 |
| mailbox | 字符串 | 一个邮箱。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *delegateUser* 为 `null`。 |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *mailbox* 为 `null` 或 `empty`。 |

### 另请参见

* class [ExchangeDelegateUser](../../exchangedelegateuser/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## CloseAccess(ExchangeDelegateUserCollection, string) {#closeaccess_2}

关闭对指定用户的指定邮箱的访问。

```csharp
public void CloseAccess(ExchangeDelegateUserCollection delegateUsers, string mailbox)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| delegateUsers | ExchangeDelegateUserCollection | 一个委托用户。 |
| mailbox | 字符串 | 一个邮箱。 |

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


