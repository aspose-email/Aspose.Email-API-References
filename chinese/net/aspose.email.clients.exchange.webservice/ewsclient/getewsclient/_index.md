---
title: "EWSClient.GetEWSClient"
second_title: "Aspose.Email 的 .NET API 参考"
description: "EWSClient 方法。初始化基于 EWSClient 的新实例"
type: docs
weight: 10
url: /zh/net/aspose.email.clients.exchange.webservice/ewsclient/getewsclient/
---
## GetEWSClient(string, ICredentials) {#getewsclient_3}

初始化基于 [`EWSClient`](../) 的新实例

```csharp
public static IEWSClient GetEWSClient(string mailboxUri, ICredentials credentials)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailboxUri | 字符串 | 邮箱的 URI |
| 凭据 | ICredentials | 包含用于身份验证的凭据。 |

### 返回值

基于 [`EWSClient`](../) 类的实例。

### 另请参见

* interface [IEWSClient](../../iewsclient/)
* class [EWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../ewsclient/)
* assembly [Aspose.Email](../../../)

---

## GetEWSClient(string, string, string) {#getewsclient_6}

初始化基于 [`EWSClient`](../) 的新实例

```csharp
public static IEWSClient GetEWSClient(string mailboxUri, string username, string password)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailboxUri | 字符串 | 邮箱的 URI |
| 用户名 | 字符串 | 用户名 |
| 密码 | 字符串 | 密码 |

### 返回值

基于 [`EWSClient`](../) 类的实例。

### 另请参见

* interface [IEWSClient](../../iewsclient/)
* class [EWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../ewsclient/)
* assembly [Aspose.Email](../../../)

---

## GetEWSClient(string, string, string, WebProxy) {#getewsclient_7}

初始化基于 [`EWSClient`](../) 的新实例

```csharp
public static IEWSClient GetEWSClient(string mailboxUri, string username, string password, 
    WebProxy proxy)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailboxUri | 字符串 | 邮箱的 URI |
| 用户名 | 字符串 | 用户名 |
| 密码 | 字符串 | 密码 |
| proxy | WebProxy | 包含 HTTP 代理设置 |

### 返回值

基于 [`EWSClient`](../) 类的实例。

### 另请参见

* interface [IEWSClient](../../iewsclient/)
* class [EWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../ewsclient/)
* assembly [Aspose.Email](../../../)

---

## GetEWSClient(string, string, string, string) {#getewsclient_8}

初始化基于 [`EWSClient`](../) 的新实例

```csharp
public static IEWSClient GetEWSClient(string mailboxUri, string username, string password, 
    string domain)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailboxUri | 字符串 | 邮箱的 URI |
| 用户名 | 字符串 | 用户名 |
| 密码 | 字符串 | 密码 |
| 域 | 字符串 | 域名 |

### 返回值

基于 [`EWSClient`](../) 类的实例。

### 另请参见

* interface [IEWSClient](../../iewsclient/)
* class [EWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../ewsclient/)
* assembly [Aspose.Email](../../../)

---

## GetEWSClient(string, string, string, string, WebProxy) {#getewsclient_9}

初始化基于 [`EWSClient`](../) 的新实例

```csharp
public static IEWSClient GetEWSClient(string mailboxUri, string username, string password, 
    string domain, WebProxy proxy)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailboxUri | 字符串 | 邮箱的 URI |
| 用户名 | 字符串 | 用户名 |
| 密码 | 字符串 | 密码 |
| 域 | 字符串 | 域名 |
| proxy | WebProxy | 包含 HTTP 代理设置 |

### 返回值

基于 [`EWSClient`](../) 类的实例。

### 另请参见

* interface [IEWSClient](../../iewsclient/)
* class [EWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../ewsclient/)
* assembly [Aspose.Email](../../../)

---

## GetEWSClient(ExchangeVersion, string, ICredentials, WebProxy) {#getewsclient_2}

初始化基于 [`EWSClient`](../) 的新实例

```csharp
public static IEWSClient GetEWSClient(ExchangeVersion serverVersion, string mailboxUri, 
    ICredentials credentials, WebProxy proxy)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| serverVersion | ExchangeVersion | Exchange 服务器版本 |
| mailboxUri | 字符串 | 邮箱的 URI |
| 凭据 | ICredentials | 包含用于身份验证的凭据。 |
| proxy | WebProxy | 包含 HTTP 代理设置 |

### 返回值

基于 [`EWSClient`](../) 类的实例。

### 另请参见

* interface [IEWSClient](../../iewsclient/)
* enum [ExchangeVersion](../../exchangeversion/)
* class [EWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../ewsclient/)
* assembly [Aspose.Email](../../../)

---

## GetEWSClient(ExchangeVersion, bool, string, string, ICredentials, WebProxy) {#getewsclient}

初始化基于 [`EWSClient`](../) 的新实例

```csharp
public static IEWSClient GetEWSClient(ExchangeVersion serverVersion, 
    bool formbasedAuthenticationRequired, string formbasedAuthenticationLocation, 
    string mailboxUri, ICredentials credentials, WebProxy proxy)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| serverVersion | ExchangeVersion | Exchange 服务器版本 |
| formbasedAuthenticationRequired | 布尔 | 如果需要表单身份验证则设为 true，否则设为 false。 |
| formbasedAuthenticationLocation | 字符串 | 表单身份验证的 URL |
| mailboxUri | 字符串 | 邮箱的 URI |
| 凭据 | ICredentials | 包含用于身份验证的凭据。 |
| proxy | WebProxy | 包含 HTTP 代理设置 |

### 返回值

基于 [`EWSClient`](../) 类的实例。

### 另请参见

* interface [IEWSClient](../../iewsclient/)
* enum [ExchangeVersion](../../exchangeversion/)
* class [EWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../ewsclient/)
* assembly [Aspose.Email](../../../)

---

## GetEWSClient(string, ICredentials, WebProxy) {#getewsclient_4}

初始化基于 [`EWSClient`](../) 的新实例

```csharp
public static IEWSClient GetEWSClient(string mailboxUri, ICredentials credentials, WebProxy proxy)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailboxUri | 字符串 | 邮箱的 URI |
| 凭据 | ICredentials | 包含用于身份验证的凭据。 |
| proxy | WebProxy | 包含 HTTP 代理设置 |

### 返回值

基于 [`EWSClient`](../) 类的实例。

### 另请参见

* interface [IEWSClient](../../iewsclient/)
* class [EWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../ewsclient/)
* assembly [Aspose.Email](../../../)

---

## GetEWSClient(ExchangeVersion, bool, string, string, ICredentials, WebProxy, Dictionary&lt;string, string&gt;) {#getewsclient_1}

初始化基于 [`EWSClient`](../) 的新实例

```csharp
public static IEWSClient GetEWSClient(ExchangeVersion serverVersion, 
    bool formbasedAuthenticationRequired, string formbasedAuthenticationLocation, 
    string mailboxUri, ICredentials credentials, WebProxy proxy, Dictionary<string, string> headers)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| serverVersion | ExchangeVersion | Exchange 服务器版本 |
| formbasedAuthenticationRequired | 布尔 | 如果需要表单身份验证则设为 true，否则设为 false。 |
| formbasedAuthenticationLocation | 字符串 | 表单身份验证的 URL |
| mailboxUri | 字符串 | 邮箱的 URI |
| 凭据 | ICredentials | 包含用于身份验证的凭据。 |
| proxy | WebProxy | 包含 HTTP 代理设置 |
| headers | Dictionary`2 | 客户端的附加标头。 |

### 返回值

基于 [`EWSClient`](../) 类的实例。

### 另请参见

* interface [IEWSClient](../../iewsclient/)
* enum [ExchangeVersion](../../exchangeversion/)
* class [EWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../ewsclient/)
* assembly [Aspose.Email](../../../)

---

## GetEWSClient(string, ICredentials, WebProxy, Dictionary&lt;string, string&gt;) {#getewsclient_5}

初始化基于 [`EWSClient`](../) 的新实例

```csharp
public static IEWSClient GetEWSClient(string mailboxUri, ICredentials credentials, WebProxy proxy, 
    Dictionary<string, string> headers)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailboxUri | 字符串 | 邮箱的 URI |
| 凭据 | ICredentials | 包含用于身份验证的凭据。 |
| proxy | WebProxy | 包含 HTTP 代理设置 |
| headers | Dictionary`2 | 客户端的附加标头。 |

### 返回值

基于 [`EWSClient`](../) 类的实例。

### 另请参见

* interface [IEWSClient](../../iewsclient/)
* class [EWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../ewsclient/)
* assembly [Aspose.Email](../../../)


