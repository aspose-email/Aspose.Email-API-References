---
title: "MapiItemType Enum"
linktitle: "MapiItemType"
articleTitle: "MapiItemType"
second_title: "Aspose.Email for C++"
description: "Представляет тип элемента MAPI, который может быть явно преобразован в объект соответствующего класса, наследующего интерфейс IMapiMessageItem."
type: docs
weight: 10
url: /ru/cpp/aspose.email.mapi/mapiitemtype/
---

## MapiItemType enumeration (8 values)

Представляет тип элемента MAPI, который может быть явно преобразован в объект соответствующего класса, наследующего интерфейс IMapiMessageItem.

| Значение | Описание |
| --- | --- |
| Нет | Неподдерживаемый тип. MapiMessage не может быть преобразован в соответствующий тип элемента. |
| Message | Электронное сообщение. Этот тип не требует преобразования. |
| Контакт | Элемент контакта. Можно преобразовать в MapiContact . if (mapiMessage.SupportedType == MapiItemType.Contact ) { var contact = ( MapiContact )mapiMessage.ToMapiMessageItem(); } |
| Calendar | Элемент календаря. Можно преобразовать в MapiCalendar . if (mapiMessage.SupportedType == MapiItemType.Calendar ) { var calendar = ( MapiCalendar )mapiMessage.ToMapiMessageItem(); } |
| DistList | Список рассылки. Можно преобразовать в MapiDistributionList . if (mapiMessage.SupportedType == MapiItemType.DistList) { var distList = ( MapiDistributionList )mapiMessage.ToMapiMessageItem(); } |
| Журнал | Запись журнала. Можно преобразовать в MapiJournal . if (mapiMessage.SupportedType == MapiItemType.Journal) { var journal = ( MapiJournal )mapiMessage.ToMapiMessageItem(); } |
| Note | StickyNote. Можно преобразовать в MapiNote . if (mapiMessage.SupportedType == MapiItemType.Note ) { var note = ( MapiNote )mapiMessage.ToMapiMessageItem(); } |
| Задача | Элемент задачи. Можно преобразовать в MapiTask . if (mapiMessage.SupportedType == MapiItemType.Task ) { var task = ( MapiTask )mapiMessage.ToMapiMessageItem(); } |

