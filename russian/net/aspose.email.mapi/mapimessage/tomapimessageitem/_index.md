---
title: "MapiMessage.ToMapiMessageItem"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiMessage. Преобразует сообщение в класс элемента, соответствующий его классу сообщения, например MapiContact для IPM.Contact"
type: docs
weight: 450
url: /ru/net/aspose.email.mapi/mapimessage/tomapimessageitem/
---
## MapiMessage.ToMapiMessageItem method

Преобразует сообщение в класс элемента, соответствующий его классу сообщения, например [`MapiContact`](../../mapicontact/) для `IPM.Contact`.

```csharp
public IMapiMessageItem ToMapiMessageItem()
```

### Возвращаемое значение

Элемент: [`MapiContact`](../../mapicontact/), [`MapiCalendar`](../../mapicalendar/), [`MapiTask`](../../mapitask/), [`MapiNote`](../../mapinote/), [`MapiJournal`](../../mapijournal/) или [`MapiDistributionList`](../../mapidistributionlist/); копия сообщения для `IPM.Note`.

### Исключения

| исключение | условие |
| --- | --- |
| NotSupportedException | Класс сообщения не относится к поддерживаемым классам. |

## Замечания

Поддерживаемые классы сообщений: `IPM.Note`, `IPM.Contact`, `IPM.DistList`, `IPM.Appointment`, `IPM.Schedule.Meeting`, `IPM.Task`, `IPM.StickyNote` и `IPM.Activity`. Проверьте [`SupportedType`](../../mapimessageitembase/supportedtype/) перед вызовом, чтобы избежать исключения.

### См. также

* interface [IMapiMessageItem](../../imapimessageitem/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


