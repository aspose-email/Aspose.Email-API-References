---
title: "EWSClient.GetEWSClient"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод EWSClient. Инициализирует новый экземпляр класса, основанного на EWSClient"
type: docs
weight: 10
url: /ru/net/aspose.email.clients.exchange.webservice/ewsclient/getewsclient/
---
## GetEWSClient(string, ICredentials) {#getewsclient_3}

Инициализирует новый экземпляр класса, основанного на [`EWSClient`](../)

```csharp
public static IEWSClient GetEWSClient(string mailboxUri, ICredentials credentials)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mailboxUri | String | URI почтового ящика |
| credentials | ICredentials | Содержит учетные данные для аутентификации. |

### Возвращаемое значение

Экземпляр класса, основанного на классе [`EWSClient`](../).

### См. также

* interface [IEWSClient](../../iewsclient/)
* class [EWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../ewsclient/)
* assembly [Aspose.Email](../../../)

---

## GetEWSClient(string, string, string) {#getewsclient_6}

Инициализирует новый экземпляр класса, основанного на [`EWSClient`](../)

```csharp
public static IEWSClient GetEWSClient(string mailboxUri, string username, string password)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mailboxUri | String | URI почтового ящика |
| username | String | Имя пользователя |
| пароль | String | Пароль |

### Возвращаемое значение

Экземпляр класса, основанного на классе [`EWSClient`](../).

### См. также

* interface [IEWSClient](../../iewsclient/)
* class [EWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../ewsclient/)
* assembly [Aspose.Email](../../../)

---

## GetEWSClient(string, string, string, WebProxy) {#getewsclient_7}

Инициализирует новый экземпляр класса, основанного на [`EWSClient`](../)

```csharp
public static IEWSClient GetEWSClient(string mailboxUri, string username, string password, 
    WebProxy proxy)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mailboxUri | String | URI почтового ящика |
| username | String | Имя пользователя |
| пароль | String | Пароль |
| прокси | WebProxy | Содержит настройки HTTP‑прокси |

### Возвращаемое значение

Экземпляр класса, основанного на классе [`EWSClient`](../).

### См. также

* interface [IEWSClient](../../iewsclient/)
* class [EWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../ewsclient/)
* assembly [Aspose.Email](../../../)

---

## GetEWSClient(string, string, string, string) {#getewsclient_8}

Инициализирует новый экземпляр класса, основанного на [`EWSClient`](../)

```csharp
public static IEWSClient GetEWSClient(string mailboxUri, string username, string password, 
    string domain)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mailboxUri | String | URI почтового ящика |
| username | String | Имя пользователя |
| пароль | String | Пароль |
| domain | String | Имя домена |

### Возвращаемое значение

Экземпляр класса, основанного на классе [`EWSClient`](../).

### См. также

* interface [IEWSClient](../../iewsclient/)
* class [EWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../ewsclient/)
* assembly [Aspose.Email](../../../)

---

## GetEWSClient(string, string, string, string, WebProxy) {#getewsclient_9}

Инициализирует новый экземпляр класса, основанного на [`EWSClient`](../)

```csharp
public static IEWSClient GetEWSClient(string mailboxUri, string username, string password, 
    string domain, WebProxy proxy)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mailboxUri | String | URI почтового ящика |
| username | String | Имя пользователя |
| пароль | String | Пароль |
| domain | String | Имя домена |
| прокси | WebProxy | Содержит настройки HTTP‑прокси |

### Возвращаемое значение

Экземпляр класса, основанного на классе [`EWSClient`](../).

### См. также

* interface [IEWSClient](../../iewsclient/)
* class [EWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../ewsclient/)
* assembly [Aspose.Email](../../../)

---

## GetEWSClient(ExchangeVersion, string, ICredentials, WebProxy) {#getewsclient_2}

Инициализирует новый экземпляр класса, основанного на [`EWSClient`](../)

```csharp
public static IEWSClient GetEWSClient(ExchangeVersion serverVersion, string mailboxUri, 
    ICredentials credentials, WebProxy proxy)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| serverVersion | ExchangeVersion | Версии сервера Exchange |
| mailboxUri | String | URI почтового ящика |
| credentials | ICredentials | Содержит учетные данные для аутентификации. |
| прокси | WebProxy | Содержит настройки HTTP‑прокси |

### Возвращаемое значение

Экземпляр класса, основанного на классе [`EWSClient`](../).

### См. также

* interface [IEWSClient](../../iewsclient/)
* enum [ExchangeVersion](../../exchangeversion/)
* class [EWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../ewsclient/)
* assembly [Aspose.Email](../../../)

---

## GetEWSClient(ExchangeVersion, bool, string, string, ICredentials, WebProxy) {#getewsclient}

Инициализирует новый экземпляр класса, основанного на [`EWSClient`](../)

```csharp
public static IEWSClient GetEWSClient(ExchangeVersion serverVersion, 
    bool formbasedAuthenticationRequired, string formbasedAuthenticationLocation, 
    string mailboxUri, ICredentials credentials, WebProxy proxy)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| serverVersion | ExchangeVersion | Версии сервера Exchange |
| formbasedAuthenticationRequired | Boolean | Установите true, если требуется аутентификация на основе формы, иначе установите false. |
| formbasedAuthenticationLocation | String | URL для аутентификации на основе формы |
| mailboxUri | String | URI почтового ящика |
| credentials | ICredentials | Содержит учетные данные для аутентификации. |
| прокси | WebProxy | Содержит настройки HTTP‑прокси |

### Возвращаемое значение

Экземпляр класса, основанного на классе [`EWSClient`](../).

### См. также

* interface [IEWSClient](../../iewsclient/)
* enum [ExchangeVersion](../../exchangeversion/)
* class [EWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../ewsclient/)
* assembly [Aspose.Email](../../../)

---

## GetEWSClient(string, ICredentials, WebProxy) {#getewsclient_4}

Инициализирует новый экземпляр класса, основанного на [`EWSClient`](../)

```csharp
public static IEWSClient GetEWSClient(string mailboxUri, ICredentials credentials, WebProxy proxy)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mailboxUri | String | URI почтового ящика |
| credentials | ICredentials | Содержит учетные данные для аутентификации. |
| прокси | WebProxy | Содержит настройки HTTP‑прокси |

### Возвращаемое значение

Экземпляр класса, основанного на классе [`EWSClient`](../).

### См. также

* interface [IEWSClient](../../iewsclient/)
* class [EWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../ewsclient/)
* assembly [Aspose.Email](../../../)

---

## GetEWSClient(ExchangeVersion, bool, string, string, ICredentials, WebProxy, Dictionary&lt;string, string&gt;) {#getewsclient_1}

Инициализирует новый экземпляр класса, основанного на [`EWSClient`](../)

```csharp
public static IEWSClient GetEWSClient(ExchangeVersion serverVersion, 
    bool formbasedAuthenticationRequired, string formbasedAuthenticationLocation, 
    string mailboxUri, ICredentials credentials, WebProxy proxy, Dictionary<string, string> headers)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| serverVersion | ExchangeVersion | Версии сервера Exchange |
| formbasedAuthenticationRequired | Boolean | Установите true, если требуется аутентификация на основе формы, иначе установите false. |
| formbasedAuthenticationLocation | String | URL для аутентификации на основе формы |
| mailboxUri | String | URI почтового ящика |
| credentials | ICredentials | Содержит учетные данные для аутентификации. |
| прокси | WebProxy | Содержит настройки HTTP‑прокси |
| заголовки | Dictionary`2 | Дополнительные заголовки для клиента. |

### Возвращаемое значение

Экземпляр класса, основанного на классе [`EWSClient`](../).

### См. также

* interface [IEWSClient](../../iewsclient/)
* enum [ExchangeVersion](../../exchangeversion/)
* class [EWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../ewsclient/)
* assembly [Aspose.Email](../../../)

---

## GetEWSClient(string, ICredentials, WebProxy, Dictionary&lt;string, string&gt;) {#getewsclient_5}

Инициализирует новый экземпляр класса, основанного на [`EWSClient`](../)

```csharp
public static IEWSClient GetEWSClient(string mailboxUri, ICredentials credentials, WebProxy proxy, 
    Dictionary<string, string> headers)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mailboxUri | String | URI почтового ящика |
| credentials | ICredentials | Содержит учетные данные для аутентификации. |
| прокси | WebProxy | Содержит настройки HTTP‑прокси |
| заголовки | Dictionary`2 | Дополнительные заголовки для клиента. |

### Возвращаемое значение

Экземпляр класса, основанного на классе [`EWSClient`](../).

### См. также

* interface [IEWSClient](../../iewsclient/)
* class [EWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../ewsclient/)
* assembly [Aspose.Email](../../../)


