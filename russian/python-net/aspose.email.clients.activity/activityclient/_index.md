---
title: "ActivityClient"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 10
url: /ru/python-net/aspose.email.clients.activity/activityclient/
---

## ActivityClient class

Обеспечивает доступ к MS Exchange Server (Office365) с использованием REST API.

Тип ActivityClient раскрывает следующие члены:
## Свойства
| Имя | Описание |
| :- | :- |
| timeout | Получает или задает количество миллисекунд, которое следует ждать до истечения времени операции.<br/>            Значение по умолчанию — 100 000 миллисекунд (100 секунд). |
| multiple_services_token_provider | Получает или задает объект, позволяющий получать OAuth токен доступа. |
| token_provider | Получает или задает объект, позволяющий получать OAuth токен доступа. |
| tenant_id | Получает или задает идентификатор арендатора |
| resource_id | Получает или задает идентификатор ресурса.<br/>            Например, для пользователей это может быть имя пользователя (UPN) или идентификатор пользователя |
## Методы
| Имя | Описание |
| :- | :- |
| get_client(token_provider, tenant_id) |  |
| get_client(token_provider, tenant_id) |  |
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

