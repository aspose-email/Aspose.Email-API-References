---
title: "IActivityClient"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 130
url: /ru/python-net/aspose.email.clients.activity/iactivityclient/
---

## IActivityClient class

Представляет интерфейс для клиента Exchange REST.

Тип IActivityClient раскрывает следующие члены:
## Свойства
| Имя | Описание |
| :- | :- |
| multiple_services_token_provider | Получает или задает объект, позволяющий получать OAuth токен доступа. |
| token_provider | Получает или задает объект, позволяющий получать OAuth токен доступа. |
| timeout | Получает или задает количество миллисекунд, которое следует ждать до истечения времени операции.<br/>            Значение по умолчанию — 100 000 миллисекунд (100 секунд). |
| tenant_id | Получает или задает идентификатор арендатора |
| resource_id | Получает или задает идентификатор ресурса.<br/>            Например, для пользователей это может быть имя пользователя (UPN) или идентификатор пользователя |
## Методы
| Имя | Описание |
| :- | :- |
| list_content(content_type) |  |
| list_content(content_type, start_time, end_time) |  |
| list_friendly_names() |  |
| list_subscriptions() |  |
| start_subscription(content_type, webhook) |  |
| stop_subscription(content_type) |  |
| fetch_content(content_id) |  |

### См. также

* namespace [aspose.email.clients.activity](/email/python-net/aspose.email.clients.activity/)
* assembly [Aspose.Email](/email/python-net/)

