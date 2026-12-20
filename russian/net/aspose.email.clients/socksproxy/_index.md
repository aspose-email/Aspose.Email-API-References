---
title: "Класс SocksProxy"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.SocksProxy. Клиент SOCKS‑прокси. Поддерживаемые версии протокола — SOCKS4 и SOCKS5"
type: docs
weight: 16020
url: /ru/net/aspose.email.clients/socksproxy/
---
## SocksProxy class

Клиент SOCKS‑прокси. Поддерживаемые версии протокола — SOCKS4 и SOCKS5.

```csharp
public class SocksProxy : Proxy
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [SocksProxy](socksproxy/#constructor)(string, int) | Инициализирует новый экземпляр класса `SocksProxy` для подключения к серверу SOCKS4 без аутентификации. |
| [SocksProxy](socksproxy/#constructor_1)(string, int, SocksVersion) | Инициализирует новый экземпляр класса `SocksProxy` для подключения к серверу SOCKS4 или SOCKS5 без аутентификации. |
| [SocksProxy](socksproxy/#constructor_2)(string, int, string) | Инициализирует новый экземпляр класса `SocksProxy` для подключения к серверу SOCKS4 без аутентификации. |
| [SocksProxy](socksproxy/#constructor_3)(string, int, string, string) | Инициализирует новый экземпляр класса `SocksProxy` для подключения к серверу SOCKS5 с указанными именем пользователя и паролем. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Address](../../aspose.email.clients/proxy/address/) { get; set; } | Имя домена или IP‑адрес прокси‑сервера |
| [Password](../../aspose.email.clients/proxy/password/) { get; set; } | Пароль для аутентификации прокси |
| [Port](../../aspose.email.clients/proxy/port/) { get; set; } | Номер порта прокси‑сервера |
| [SupportedAuthenticationMethods](../../aspose.email.clients/socksproxy/supportedauthenticationmethods/) { get; set; } | Поддерживаемые методы аутентификации для подключения к SOCKS‑серверу |
| [Username](../../aspose.email.clients/proxy/username/) { get; set; } | Имя пользователя для аутентификации прокси |
| [Version](../../aspose.email.clients/socksproxy/version/) { get; set; } | Требуемая версия SOCKS‑сервера. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [Dispose](../../aspose.email.clients/proxy/dispose/)() | Освобождает этот экземпляр и запрашивает закрытие базового TCP‑соединения. |
| [GetStream](../../aspose.email.clients/proxy/getstream/)(string, int) | Возвращает настроенный сетевой поток для передачи данных к требуемому хосту через прокси‑сервер. |
| override [SetUpStream](../../aspose.email.clients/socksproxy/setupstream/)(Stream, string, int) | Настраивает прокси‑сервер для передачи данных к целевому хосту. |

### См. также

* class [Proxy](../proxy/)
* namespace [Aspose.Email.Clients](../../aspose.email.clients/)
* assembly [Aspose.Email](../../)


