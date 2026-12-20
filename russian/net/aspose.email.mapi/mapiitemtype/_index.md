---
title: "Перечисление MapiItemType"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.Mapi.MapiItemType. Определяет тип элемента Outlook, который определяет класс, в который конвертирует ToMapiMessageItem."
type: docs
weight: 17370
url: /ru/net/aspose.email.mapi/mapiitemtype/
---
## MapiItemType enumeration

Определяет тип элемента Outlook, который определяет класс, в который конвертирует [`ToMapiMessageItem`](../mapimessage/tomapimessageitem/).

```csharp
public enum MapiItemType
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| None | `0` | Неподдерживаемый тип; сообщение нельзя конвертировать. |
| Message | `1` | Электронное письмо; конвертация не требуется. |
| Contact | `2` | Элемент контакта. Может быть конвертирован в [`MapiContact`](../mapicontact/). |
| Calendar | `3` | Элемент календаря. Может быть конвертирован в [`MapiCalendar`](../mapicalendar/). |
| DistList | `4` | Список рассылки. Может быть конвертирован в [`MapiDistributionList`](../mapidistributionlist/). |
| Journal | `5` | Запись журнала. Может быть конвертирована в [`MapiJournal`](../mapijournal/). |
| Note | `6` | Заметка. Может быть конвертирована в [`MapiNote`](../mapinote/). |
| Task | `7` | Задача. Может быть конвертирована в [`MapiTask`](../mapitask/). |

### См. также

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


