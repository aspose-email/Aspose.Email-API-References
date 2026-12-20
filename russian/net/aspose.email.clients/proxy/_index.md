---
title: "Класс Proxy"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.Proxy. Базовый прокси‑клиент"
type: docs
weight: 15860
url: /ru/net/aspose.email.clients/proxy/
---
## Proxy class

Базовый клиент прокси.

```csharp
public abstract class Proxy : IDisposable
```

## Свойства

| Имя | Описание |
| --- | --- |
| [Address](../../aspose.email.clients/proxy/address/) { get; set; } | Имя домена или IP‑адрес прокси‑сервера |
| [Password](../../aspose.email.clients/proxy/password/) { get; set; } | Пароль для аутентификации прокси |
| [Port](../../aspose.email.clients/proxy/port/) { get; set; } | Номер порта прокси‑сервера |
| [Username](../../aspose.email.clients/proxy/username/) { get; set; } | Имя пользователя для аутентификации прокси |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [Dispose](../../aspose.email.clients/proxy/dispose/)() | Освобождает этот экземпляр и запрашивает закрытие базового TCP‑соединения. |
| [GetStream](../../aspose.email.clients/proxy/getstream/)(string, int) | Возвращает настроенный сетевой поток для передачи данных к требуемому хосту через прокси‑сервер. |
| abstract [SetUpStream](../../aspose.email.clients/proxy/setupstream/)(Stream, string, int) | Настраивает прокси‑сервер для передачи данных к целевому хосту. |

### См. также

* namespace [Aspose.Email.Clients](../../aspose.email.clients/)
* assembly [Aspose.Email](../../)


