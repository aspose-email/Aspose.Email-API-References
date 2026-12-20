---
title: "Класс JmapSessionInfo"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Clients.Jmap.JmapSessionInfo класс. Ресурс JMAP Session. Получается один раз запросом GET без тела с известного URL и кэшируется, описывает возможности сервера, учётные записи и шаблоны URL, используемые для всех последующих запросов."
type: docs
weight: 15670
url: /ru/net/aspose.email.clients.jmap/jmapsessioninfo/
---
## JmapSessionInfo class

Ресурс JMAP Session. Получается один раз (GET, без тела) из известного URL и кэшируется; описывает возможности сервера, учётные записи и шаблоны URL, используемые для каждого последующего запроса.

```csharp
public sealed class JmapSessionInfo
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [JmapSessionInfo](jmapsessioninfo/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Accounts](../../aspose.email.clients.jmap/jmapsessioninfo/accounts/) { get; } | Отображение идентификатора учётной записи на информацию об учётной записи. |
| [ApiUrl](../../aspose.email.clients.jmap/jmapsessioninfo/apiurl/) { get; } | Конечная точка для POST запросов вызова методов JMAP. |
| [Capabilities](../../aspose.email.clients.jmap/jmapsessioninfo/capabilities/) { get; } | Ключ — URN возможности, например "urn:ietf:params:jmap:core" → настройки возможности. |
| [DownloadUrl](../../aspose.email.clients.jmap/jmapsessioninfo/downloadurl/) { get; } | Шаблон URL с заполнителями {accountId},{blobId},{type},{name} для загрузки блобов. |
| [EventSourceUrl](../../aspose.email.clients.jmap/jmapsessioninfo/eventsourceurl/) { get; } | Шаблон URL для push‑потока EventSource; клиент сохраняет его, но не открывает живой поток. |
| [PrimaryAccounts](../../aspose.email.clients.jmap/jmapsessioninfo/primaryaccounts/) { get; } | URN возможности → идентификатор учётной записи, используемый по умолчанию для этой возможности. |
| [State](../../aspose.email.clients.jmap/jmapsessioninfo/state/) { get; } | Неявная строка; меняется каждый раз, когда изменяется любой элемент объекта Session. |
| [UploadUrl](../../aspose.email.clients.jmap/jmapsessioninfo/uploadurl/) { get; } | Шаблон URL с заполнителем {accountId}; цель POST для загрузки блоба. |
| [Username](../../aspose.email.clients.jmap/jmapsessioninfo/username/) { get; } | Имя пользователя аутентифицированного пользователя. |

### См. также

* namespace [Aspose.Email.Clients.Jmap](../../aspose.email.clients.jmap/)
* assembly [Aspose.Email](../../)


