---
title: "IActivityClient.StartSubscription"
second_title: "Aspose.Email для .NET справка по API"
description: "IActivityClient method. Запускает подписку на указанный тип контента. Если подписка на указанный тип контента уже существует, эта операция используется для  обновления свойств активного webhook  включения webhook, который был отключен из‑за избыточных неудачных уведомлений  повторного включения истёкшего webhook путем указания более поздней или нулевой даты истечения  удаления webhook"
type: docs
weight: 110
url: /ru/net/aspose.email.clients.activity/iactivityclient/startsubscription/
---
## IActivityClient.StartSubscription method

Запускает подписку на указанный тип контента. Если подписка на указанный тип контента уже существует, эта операция используется для: - обновления свойств активного веб‑хука - включения веб‑хука, отключённого из‑за избыточных неудачных уведомлений - повторного включения истёкшего веб‑хука путем указания более поздней или нулевой даты истечения - удаления веб‑хука

```csharp
public Subscription StartSubscription(string contentType, Webhook webhook)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| contentType | String | Указывает тип контента. |
| webhook | Webhook | Указывает настроенный webhook |

### Возвращаемое значение

Подписка в текущем состоянии

### См. также

* class [Subscription](../../subscription/)
* class [Webhook](../../webhook/)
* interface [IActivityClient](../)
* namespace [Aspose.Email.Clients.Activity](../../iactivityclient/)
* assembly [Aspose.Email](../../../)


