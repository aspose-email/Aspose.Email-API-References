---
title: "Класс CalendarInfo"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Clients.Graph.CalendarInfo class. Представляет информацию о календаре"
type: docs
weight: 14540
url: /ru/net/aspose.email.clients.graph/calendarinfo/
---
## CalendarInfo class

Представляет коллекцию GraphCalendarInfo.

```csharp
public class CalendarInfo : BaseRestObject
```

## Свойства

| Имя | Описание |
| --- | --- |
| [CanEdit](../../aspose.email.clients.graph/calendarinfo/canedit/) { get; set; } | true, если пользователь может записывать в календарь, иначе false. |
| [CanShare](../../aspose.email.clients.graph/calendarinfo/canshare/) { get; set; } | true, если у пользователя есть разрешение делиться календарём, иначе false. Только пользователь, создавший календарь, может им делиться. |
| [CanViewPrivateItems](../../aspose.email.clients.graph/calendarinfo/canviewprivateitems/) { get; set; } | true, если пользователь может читать элементы календаря, помеченные как приватные, иначе false. |
| [Color](../../aspose.email.clients.graph/calendarinfo/color/) { get; set; } | Указывает цветовую тему для различения календаря от других календарей в пользовательском интерфейсе. Значения свойства: auto, lightBlue, lightGreen, lightOrange, lightGray, lightYellow, lightTeal, lightPink, lightBrown, lightRed, maxColor. |
| [DefaultOnlineMeetingProvider](../../aspose.email.clients.graph/calendarinfo/defaultonlinemeetingprovider/) { get; set; } | Поставщик онлайн‑встреч по умолчанию для встреч, отправляемых из этого календаря. Возможные значения: unknown, skypeForBusiness, skypeForConsumer, teamsForBusiness. |
| [IsDefaultCalendar](../../aspose.email.clients.graph/calendarinfo/isdefaultcalendar/) { get; set; } | true, если это календарь по умолчанию, в котором новые события создаются по умолчанию, иначе false. |
| [IsRemovable](../../aspose.email.clients.graph/calendarinfo/isremovable/) { get; set; } | Указывает, может ли этот пользовательский календарь быть удалён из почтового ящика пользователя. |
| [IsTallyingResponses](../../aspose.email.clients.graph/calendarinfo/istallyingresponses/) { get; set; } | Указывает, поддерживает ли этот пользовательский календарь отслеживание ответов на встречи. Только приглашения на встречи, отправленные из основных календарей пользователей, поддерживают отслеживание ответов. |
| virtual [ItemId](../../aspose.email.clients.graph/calendarinfo/itemid/) { get; } | Получает строковое представление идентификатора записи. |
| virtual [Name](../../aspose.email.clients.graph/calendarinfo/name/) { get; set; } | Получает или задаёт имя календаря. |
| [Owner](../../aspose.email.clients.graph/calendarinfo/owner/) { get; set; } | Если задано, это представляет пользователя, создавшего или добавившего календарь. Для календаря, который пользователь создал или добавил, свойство owner устанавливается в значение пользователя. Для календаря, которым поделились с пользователем, свойство owner устанавливается в значение лица, поделившегося этим календарём с пользователем. |
| virtual [Properties](../../aspose.email.clients.graph/baserestobject/properties/) { get; } | Получает свойства MAPI. |

### См. также

* class [BaseRestObject](../baserestobject/)
* namespace [Aspose.Email.Clients.Graph](../../aspose.email.clients.graph/)
* assembly [Aspose.Email](../../)


