---
title: "Класс MessageObject"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.Msg.MessageObject. Представляет объект сообщения Outlook. При оценочной версии при загрузке сообщения читается только 1 вложение и 1 получатель, при сохранении будет добавлен водяной знак."
type: docs
weight: 17790
url: /ru/net/aspose.email.mapi.msg/messageobject/
---
## MessageObject class

Представляет объект сообщения Outlook. Ограничения оценки: при загрузке сообщения читается только 1 вложение и 1 получатель, при сохранении будет добавлен водяной знак.

```csharp
public sealed class MessageObject : IMessageObjectPropertyContainer
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MessageObject](messageobject/#constructor)(Stream, MessageObjectLoadFormat) | Инициализирует новый экземпляр класса `MessageObject`. |
| [MessageObject](messageobject/#constructor_1)(string, MessageObjectLoadFormat) | Инициализирует новый экземпляр класса `MessageObject`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Attachments](../../aspose.email.mapi.msg/messageobject/attachments/) { get; } | Возвращает вложения `MessageObject`. |
| [Codepage](../../aspose.email.mapi.msg/messageobject/codepage/) { get; } | Получает кодовую страницу, используемую для кодирования/декодирования строковых свойств в случае, если для них используется тип PT_STRING8. |
| [Properties](../../aspose.email.mapi.msg/messageobject/properties/) { get; } | Получает свойства `MessageObject`. |
| [Recipients](../../aspose.email.mapi.msg/messageobject/recipients/) { get; } | Получает получателей `MessageObject`. |

## Методы

| Имя | Описание |
| --- | --- |
| [GetIdForNamedProperty](../../aspose.email.mapi.msg/messageobject/getidfornamedproperty/)() | Получает идентификатор, используемый для именованного свойства; именованные свойства являются специальными свойствами и их идентификаторы должны находиться в диапазоне [0x8000,0xfffe], выравниваясь последовательно, начиная с 0x8000. Используйте этот метод, чтобы найти доступный идентификатор, поскольку вычислить его самостоятельно может быть сложно. |
| [Save](../../aspose.email.mapi.msg/messageobject/save/#save)(Stream, MessageObjectSaveFormat) | Сохраняет текущий объект сообщения в указанный поток. |
| [Save](../../aspose.email.mapi.msg/messageobject/save/#save_1)(string, MessageObjectSaveFormat) | Сохраняет текущий объект сообщения в указанный файл. |

### См. также

* interface [IMessageObjectPropertyContainer](../imessageobjectpropertycontainer/)
* namespace [Aspose.Email.Mapi.Msg](../../aspose.email.mapi.msg/)
* assembly [Aspose.Email](../../)


