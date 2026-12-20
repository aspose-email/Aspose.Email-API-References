---
title: "FollowUpManager.GetReactions"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод FollowUpManager. Получает реакции, такие как сердце и т.п., которые пользователи оставили на сообщение"
type: docs
weight: 80
url: /ru/net/aspose.email.mapi/followupmanager/getreactions/
---
## FollowUpManager.GetReactions method

Получает реакции (лайк, сердце и т.д.), которые пользователи оставили к сообщению.

```csharp
public static IList<UserReaction> GetReactions(MapiMessageItemBase message)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MapiMessageItemBase | Сообщение для чтения. |

### Возвращаемое значение

Реакции к сообщению; пустой список, если их нет.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Если *message* равен null. |

### См. также

* class [UserReaction](../../userreaction/)
* class [MapiMessageItemBase](../../mapimessageitembase/)
* class [FollowUpManager](../)
* namespace [Aspose.Email.Mapi](../../followupmanager/)
* assembly [Aspose.Email](../../../)


