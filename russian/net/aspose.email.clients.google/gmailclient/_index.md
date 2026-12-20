---
title: "Класс GmailClient"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.Google.GmailClient. Базовый класс для клиента Gmail"
type: docs
weight: 14390
url: /ru/net/aspose.email.clients.google/gmailclient/
---
## GmailClient class

Базовый класс для клиента Gmail

```csharp
public abstract class GmailClient : IBaseGmailClient
```

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [AccessToken](../../aspose.email.clients.google/gmailclient/accesstoken/) { get; set; } | Получает или задает токен доступа OAuth 2.0. Если установлен токен обновления, токен доступа генерируется автоматически. |
| virtual [DefaultEmail](../../aspose.email.clients.google/gmailclient/defaultemail/) { get; } | Получает или задает адрес электронной почты по умолчанию |
| virtual [Proxy](../../aspose.email.clients.google/gmailclient/proxy/) { get; set; } | Получает или задает прокси. |
| virtual [Timeout](../../aspose.email.clients.google/gmailclient/timeout/) { get; set; } | Получает или задает количество миллисекунд ожидания до истечения времени операции. Значение по умолчанию — 100 000 миллисекунд (100 секунд). |
| static [DefaultTimeout](../../aspose.email.clients.google/gmailclient/defaulttimeout/) { get; set; } | Получает или задает значение тайм‑аута по умолчанию для экземпляров клиента ActiveSync. Значение по умолчанию — 100 000 миллисекунд (100 секунд). |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [Dispose](../../aspose.email.clients.google/gmailclient/dispose/)() | Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| virtual [RefreshToken](../../aspose.email.clients.google/gmailclient/refreshtoken/)() | Обновить токен доступа |
| static [GetInstance](../../aspose.email.clients.google/gmailclient/getinstance/#getinstance_1)(string, string) | Получает экземпляр клиента Gmail |
| static [GetInstance](../../aspose.email.clients.google/gmailclient/getinstance/#getinstance)(string, IWebProxy, string) | Получает экземпляр клиента Gmail |
| static [GetInstance](../../aspose.email.clients.google/gmailclient/getinstance/#getinstance_3)(string, string, string, string) | Получает экземпляр клиента Gmail |
| static [GetInstance](../../aspose.email.clients.google/gmailclient/getinstance/#getinstance_2)(string, string, string, IWebProxy, string) | Получает экземпляр клиента Gmail |
| static [GetInstanceAsync](../../aspose.email.clients.google/gmailclient/getinstanceasync/#getinstanceasync_1)(string, string) | Получает экземпляр клиента Gmail для асинхронной операции. |
| static [GetInstanceAsync](../../aspose.email.clients.google/gmailclient/getinstanceasync/#getinstanceasync)(string, IWebProxy, string) | Получает экземпляр клиента Gmail для асинхронной операции. |
| static [GetInstanceAsync](../../aspose.email.clients.google/gmailclient/getinstanceasync/#getinstanceasync_3)(string, string, string, string) | Получает экземпляр клиента Gmail для асинхронной операции. |
| static [GetInstanceAsync](../../aspose.email.clients.google/gmailclient/getinstanceasync/#getinstanceasync_2)(string, string, string, IWebProxy, string) | Получает экземпляр клиента Gmail для асинхронной операции. |

### См. также

* interface [IBaseGmailClient](../ibasegmailclient/)
* namespace [Aspose.Email.Clients.Google](../../aspose.email.clients.google/)
* assembly [Aspose.Email](../../)


