---
title: "FollowUpManager.SetFlag"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод FollowUpManager. Устанавливает флаг последующего действия на сообщение"
type: docs
weight: 130
url: /ru/net/aspose.email.mapi/followupmanager/setflag/
---
## SetFlag(MapiMessageItemBase, string) {#setflag}

Устанавливает флаг последующего действия в сообщении.

```csharp
public static void SetFlag(MapiMessageItemBase message, string flagRequest)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MapiMessageItemBase | Сообщение для пометки. |
| flagRequest | String | Запрашиваемое действие, которое Outlook отображает с флагом, например `Follow up`. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Если *flagRequest* равно null или пустой. |
| ArgumentNullException | Если *message* равен null. |

### См. также

* class [MapiMessageItemBase](../../mapimessageitembase/)
* class [FollowUpManager](../)
* namespace [Aspose.Email.Mapi](../../followupmanager/)
* assembly [Aspose.Email](../../../)

---

## SetFlag(MapiMessageItemBase, string, DateTime, DateTime) {#setflag_1}

Устанавливает флаг последующего действия с датой начала и датой завершения в сообщении.

```csharp
public static void SetFlag(MapiMessageItemBase message, string flagRequest, DateTime startDate, 
    DateTime dueDate)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MapiMessageItemBase | Сообщение для пометки. |
| flagRequest | String | Запрашиваемое действие, которое Outlook отображает с флагом, например `Follow up`. |
| startDate | DateTime | Дата начала отслеживания. |
| dueDate | DateTime | Дата завершения отслеживания. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Если *flagRequest* равно null или пустой. |
| ArgumentNullException | Если *message* равен null. |

### См. также

* class [MapiMessageItemBase](../../mapimessageitembase/)
* class [FollowUpManager](../)
* namespace [Aspose.Email.Mapi](../../followupmanager/)
* assembly [Aspose.Email](../../../)


