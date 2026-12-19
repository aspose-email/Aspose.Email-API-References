---
title: "Класс Aspose::Email::Mapi::Msg::MessageObject"
linktitle: "MessageObject"
articleTitle: "MessageObject"
second_title: "Aspose.Email for C++"
description: "Представляет объект сообщения Outlook."
type: docs
weight: 10
url: /ru/cpp/aspose.email.mapi.msg/messageobject/
---

## MessageObject class

**Inherits:** Aspose::Email::Mapi::Msg::IMessageObjectPropertyContainer

Представляет объект сообщения Outlook. Ограничения оценки: при загрузке сообщения читается только 1 вложение и 1 получатель, при сохранении сообщения будет добавлен водяной знак.

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MessageObject (3 overloads)](./messageobject/) | Инициализирует новый экземпляр класса MessageObject, используемый внутри для вложенных сообщений. |

## Методы

| Имя | Описание |
| --- | --- |
| [get_Attachments](./get_attachments/) | Получает вложения объекта MessageObject. |
| [get_Codepage](./get_codepage/) | Получает кодовую страницу, используемую для кодирования/декодирования строковых свойств в случае, если используется тип MapiType::PT_STRING8. |
| [get_Properties](./get_properties/) | Получает свойства объекта MessageObject. |
| [get_Recipients](./get_recipients/) | Получает получателей объекта MessageObject. |
| [GetIdForNamedProperty](./getidfornamedproperty/) | Получает идентификатор, используемый для именованного свойства; именованные свойства являются специальными свойствами и их идентификаторы должны находиться в диапазоне [0x8000,0xfffe], выравниваясь последовательно, начиная с 0x8000. Используйте этот метод, чтобы найти доступный идентификатор, так как вычислить его самостоятельно может быть сложно. |
| [Save (2 overloads)](./save/) | Сохраняет текущий объект сообщения в указанный поток. |

