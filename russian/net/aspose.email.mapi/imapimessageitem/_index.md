---
title: "Интерфейс IMapiMessageItem"
second_title: "Aspose.Email для .NET справка по API"
description: "Интерфейс Aspose.Email.Mapi.IMapiMessageItem. Общий интерфейс элементов Outlook: сообщения, встречи, задачи, контакты, заметки, записи журнала и списки рассылки"
type: docs
weight: 16730
url: /ru/net/aspose.email.mapi/imapimessageitem/
---
## IMapiMessageItem interface

Общий интерфейс элементов Outlook: сообщения, встречи, задачи, контакты, заметки, записи журнала и списки рассылки.

```csharp
public interface IMapiMessageItem
```

## Свойства

| Имя | Описание |
| --- | --- |
| [Body](../../aspose.email.mapi/imapimessageitem/body/) { get; set; } | Получает или задает тело элемента в виде простого текста. |
| [MessageClass](../../aspose.email.mapi/imapimessageitem/messageclass/) { get; } | Получает класс сообщения элемента, например `IPM.Note` или `IPM.Contact`. |
| [Subject](../../aspose.email.mapi/imapimessageitem/subject/) { get; set; } | Получает или задает тему элемента. |
| [SupportedType](../../aspose.email.mapi/imapimessageitem/supportedtype/) { get; } | Получает тип элемента, определяемый его классом сообщения. |

## Замечания

Реализовано в [`MapiMessage`](../mapimessage/) и в классах элементов, наследующихся от [`MapiMessageItemBase`](../mapimessageitembase/). [`ToMapiMessageItem`](../mapimessage/tomapimessageitem/) возвращает класс элемента, соответствующий классу сообщения, поэтому проверьте [`SupportedType`](./supportedtype/) или тип результата во время выполнения.

### См. также

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


