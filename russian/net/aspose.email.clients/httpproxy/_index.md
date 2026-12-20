---
title: "Класс HttpProxy"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.HttpProxy. HTTP‑прокси клиент"
type: docs
weight: 14910
url: /ru/net/aspose.email.clients/httpproxy/
---
## HttpProxy class

Клиент HTTP‑прокси.

```csharp
public class HttpProxy : Proxy, IWebProxy
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [HttpProxy](httpproxy/#constructor)(string, int) | Инициализирует новый экземпляр класса `HttpProxy` для подключения к прокси‑серверу без аутентификации. |
| [HttpProxy](httpproxy/#constructor_1)(string, int, string, string) | Инициализирует новый экземпляр класса `HttpProxy` для подключения к прокси‑серверу с указанными именем пользователя и паролем. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Address](../../aspose.email.clients/proxy/address/) { get; set; } | Имя домена или IP‑адрес прокси‑сервера |
| [Credentials](../../aspose.email.clients/httpproxy/credentials/) { get; set; } | Учётные данные, отправляемые на прокси‑сервер для аутентификации. |
| [Password](../../aspose.email.clients/proxy/password/) { get; set; } | Пароль для аутентификации прокси |
| [Port](../../aspose.email.clients/proxy/port/) { get; set; } | Номер порта прокси‑сервера |
| [SupportedAuthenticationMethods](../../aspose.email.clients/httpproxy/supportedauthenticationmethods/) { get; set; } | Поддерживаемые методы аутентификации для подключения к HTTP‑прокси. |
| [Username](../../aspose.email.clients/proxy/username/) { get; set; } | Имя пользователя для аутентификации прокси |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [Dispose](../../aspose.email.clients/proxy/dispose/)() | Освобождает этот экземпляр и запрашивает закрытие базового TCP‑соединения. |
| virtual [GetProxy](../../aspose.email.clients/httpproxy/getproxy/)(Uri) | Возвращает URI прокси. |
| [GetStream](../../aspose.email.clients/proxy/getstream/)(string, int) | Возвращает настроенный сетевой поток для передачи данных к требуемому хосту через прокси‑сервер. |
| virtual [IsBypassed](../../aspose.email.clients/httpproxy/isbypassed/)(Uri) | Указывает, что прокси не должен использоваться для указанного хоста. |
| override [SetUpStream](../../aspose.email.clients/httpproxy/setupstream/)(Stream, string, int) | Настраивает прокси‑сервер для передачи данных к целевому хосту. |

### См. также

* class [Proxy](../proxy/)
* namespace [Aspose.Email.Clients](../../aspose.email.clients/)
* assembly [Aspose.Email](../../)


