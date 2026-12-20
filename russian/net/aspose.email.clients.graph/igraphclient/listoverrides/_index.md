---
title: "IGraphClient.ListOverrides"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClient. Получить переопределения, которые пользователь настроил для постоянной классификации сообщений от определённых отправителей определённым образом. Каждое переопределение соответствует SMTP‑адресу отправителя. Изначально у пользователя нет никаких переопределений. Разрешения. Для вызова этого API требуется одно из следующих разрешений. Чтобы узнать больше, включая то, как выбрать разрешения, см. раздел Permissions. Delegated work or school account Mail.Read Delegated personal Microsoft account Mail.Read Application Mail.Read"
type: docs
weight: 480
url: /ru/net/aspose.email.clients.graph/igraphclient/listoverrides/
---
## IGraphClient.ListOverrides method

Получить переопределения, которые пользователь настроил для постоянной классификации сообщений от определённых отправителей определённым образом. Каждое переопределение соответствует SMTP‑адресу отправителя. Изначально у пользователя нет переопределений. Разрешения: для вызова этого API требуется одно из следующих разрешений. Подробнее, включая выбор разрешений, см. Разрешения. Делегированные (учетная запись работы или учебы) Mail.Read Делегированные (личная учетная запись Microsoft) Mail.Read Приложение Mail.Read

```csharp
public List<ClassificationOverride> ListOverrides(ODataQueryBuilder queryBuilder = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| queryBuilder | ODataQueryBuilder | Необязательный конструктор OData‑запросов для фильтрации переопределений. |

### См. также

* class [ClassificationOverride](../../classificationoverride/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)


