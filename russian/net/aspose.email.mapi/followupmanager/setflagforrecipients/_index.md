---
title: "FollowUpManager.SetFlagForRecipients"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод FollowUpManager. Устанавливает флаг на черновике сообщения, который напоминает получателям о необходимости последующего действия"
type: docs
weight: 140
url: /ru/net/aspose.email.mapi/followupmanager/setflagforrecipients/
---
## SetFlagForRecipients(MapiMessageItemBase, string) {#setflagforrecipients}

Устанавливает флаг в черновике сообщения, который напоминает получателям о необходимости последующего действия.

```csharp
public static void SetFlagForRecipients(MapiMessageItemBase message, string flagRequest)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MapiMessageItemBase | Черновик сообщения, который нужно пометить. |
| flagRequest | String | Запрашиваемое действие, которое получатели видят с флагом. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *message* равно `null`. |
| ArgumentException | *flagRequest* равно `null` или пусто. |
| InvalidOperationException | Сообщение не является черновиком (оно уже отправлено). |

### См. также

* class [MapiMessageItemBase](../../mapimessageitembase/)
* class [FollowUpManager](../)
* namespace [Aspose.Email.Mapi](../../followupmanager/)
* assembly [Aspose.Email](../../../)

---

## SetFlagForRecipients(MapiMessageItemBase, string, DateTime) {#setflagforrecipients_1}

Устанавливает флаг с напоминанием в черновике сообщения, который напоминает получателям о необходимости последующего действия.

```csharp
public static void SetFlagForRecipients(MapiMessageItemBase message, string flagRequest, 
    DateTime reminderTime)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MapiMessageItemBase | Черновик сообщения, который нужно пометить. |
| flagRequest | String | Запрашиваемое действие, которое получатели видят с флагом. |
| reminderTime | DateTime | Дата и время, когда получатели получают напоминание. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *message* равно `null`. |
| ArgumentException | *flagRequest* равно `null` или пусто. |
| InvalidOperationException | Сообщение не является черновиком (оно уже отправлено). |

### См. также

* class [MapiMessageItemBase](../../mapimessageitembase/)
* class [FollowUpManager](../)
* namespace [Aspose.Email.Mapi](../../followupmanager/)
* assembly [Aspose.Email](../../../)


