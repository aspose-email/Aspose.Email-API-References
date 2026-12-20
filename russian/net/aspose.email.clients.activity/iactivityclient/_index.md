---
title: "Интерфейс IActivityClient"
second_title: "Aspose.Email для .NET справка по API"
description: "Интерфейс Aspose.Email.Clients.Activity.IActivityClient. Представляет интерфейс для клиента Exchange REST"
type: docs
weight: 1160
url: /ru/net/aspose.email.clients.activity/iactivityclient/
---
## IActivityClient interface

Представляет интерфейс для клиента Exchange REST.

```csharp
public interface IActivityClient : IDisposable
```

## Свойства

| Имя | Описание |
| --- | --- |
| [MultipleServicesTokenProvider](../../aspose.email.clients.activity/iactivityclient/multipleservicestokenprovider/) { get; set; } | Получает или задает объект, позволяющий получать токен доступа OAuth. |
| [Proxy](../../aspose.email.clients.activity/iactivityclient/proxy/) { get; set; } | Получает или задает данные для проксирования доступа к серверу Exchange. |
| [ResourceId](../../aspose.email.clients.activity/iactivityclient/resourceid/) { get; set; } | Получает или задает идентификатор ресурса. Например, для пользователей это может быть имя пользователя (UPN) или идентификатор пользователя. |
| [TenantId](../../aspose.email.clients.activity/iactivityclient/tenantid/) { get; set; } | Получает или задает идентификатор арендатора. |
| [Timeout](../../aspose.email.clients.activity/iactivityclient/timeout/) { get; set; } | Получает или задает количество миллисекунд ожидания до истечения времени операции. Значение по умолчанию — 100 000 миллисекунд (100 секунд). |
| [TokenProvider](../../aspose.email.clients.activity/iactivityclient/tokenprovider/) { get; set; } | Получает или задает объект, позволяющий получать токен доступа OAuth. |

## Методы

| Имя | Описание |
| --- | --- |
| [FetchContent](../../aspose.email.clients.activity/iactivityclient/fetchcontent/)(string) | Эта операция получает содержимое, доступное для извлечения по указанному идентификатору контента. |
| [ListContent](../../aspose.email.clients.activity/iactivityclient/listcontent/#listcontent)(string) | Эта операция выводит список содержимого, доступного для извлечения для указанного типа контента. Содержимое представляет собой агрегацию действий и событий, собранных с нескольких серверов в разных дата‑центрах. Содержимое будет перечислено в порядке появления агрегатов, однако события и действия внутри агрегатов не гарантируются как последовательные. По умолчанию, если параметры startTime и endTime опущены, возвращается содержимое, доступное за последние 24 часа. |
| [ListContent](../../aspose.email.clients.activity/iactivityclient/listcontent/#listcontent_1)(string, DateTime?, DateTime?) | Эта операция выводит список содержимого, доступного для извлечения для указанного типа контента. Содержимое представляет собой агрегацию действий и событий, собранных с нескольких серверов в разных дата‑центрах. Содержимое будет перечислено в порядке появления агрегатов, однако события и действия внутри агрегатов не гарантируются как последовательные. |
| [ListFriendlyNames](../../aspose.email.clients.activity/iactivityclient/listfriendlynames/)() | Эта операция получает удобочитаемые имена объектов в потоке данных, идентифицированных по GUID. |
| [ListSubscriptions](../../aspose.email.clients.activity/iactivityclient/listsubscriptions/)() | Эта операция возвращает коллекцию текущих подписок вместе с соответствующими веб‑хуками. |
| [StartSubscription](../../aspose.email.clients.activity/iactivityclient/startsubscription/)(string, Webhook) | Запускает подписку на указанный тип контента. Если подписка на указанный тип контента уже существует, эта операция используется для: - обновления свойств активного веб‑хука - включения веб‑хука, отключённого из‑за избыточных неудачных уведомлений - повторного включения истёкшего веб‑хука путем указания более поздней или нулевой даты истечения - удаления веб‑хука |
| [StopSubscription](../../aspose.email.clients.activity/iactivityclient/stopsubscription/)(string) | Эта операция останавливает подписку на указанный тип контента. Когда подписка остановлена, вы больше не будете получать уведомления и не сможете извлекать доступное содержимое. Если подписка позже будет возобновлена, вы получите доступ к новому содержимому с этого момента. Вы не сможете извлечь содержимое, которое было доступно в период между остановкой и возобновлением подписки. |

### См. также

* namespace [Aspose.Email.Clients.Activity](../../aspose.email.clients.activity/)
* assembly [Aspose.Email](../../)


