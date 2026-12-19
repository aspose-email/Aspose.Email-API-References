---
title: "Aspose::Email::Mapi::MapiNote класс"
linktitle: "MapiNote"
articleTitle: "MapiNote"
second_title: "Aspose.Email for C++"
description: "Представляет элемент MAPI заметки (\"липкая заметка\")."
type: docs
weight: 10
url: /ru/cpp/aspose.email.mapi/mapinote/
---

## MapiNote class

**Inherits:** Aspose::Email::Mapi::MapiMessageItemBase

Представляет элемент MAPI заметки ("липкая заметка").

Этот класс служит оболочкой для MapiMessage, упрощая процесс обработки информации о заметках из свойств MAPI. Он предоставляет более интуитивный интерфейс для доступа и манипулирования данными заметок внутри сообщения MAPI.

В следующем примере демонстрируется, как получить объект MapiNote из MapiMessage.

```csharp
var msg = MapiMessage.Load("note.msg");
 
// Проверьте, является ли загруженное сообщение поддерживаемым типом заметки
if (msg.SupportedType == MapiItemType.Note)
{
 // Преобразуйте сообщение MAPI в объект MapiNote
    var mapiNote = (MapiNote)msg.ToMapiMessageItem();
 
 // Отобразите некоторую информацию о заметке
    Console.WriteLine(mapiNote.Color);
    Console.WriteLine(mapiNote.Body);
}
```

```vb
Dim msg = MapiMessage.Load("note.msg")
 
' Check if the loaded message is a supported note type
If msg.SupportedType = MapiItemType.Note Then
    ' Convert the MAPI message to a MapiNote object
    Dim mapiNote = DirectCast(msg.ToMapiMessageItem(), MapiNote)
 
 ' Display some note info
    Console.WriteLine(mapiNote.Color)
    Console.WriteLine(mapiNote.Body)
End If
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiNote (3 overloads)](./mapinote/) | Инициализирует новый экземпляр класса MapiNote. |

## Методы

| Имя | Описание |
| --- | --- |
| [ConvertToMapiMessage](./converttomapimessage/) | Преобразует объект заметки в сообщение mapi |
| [get_Color](./get_color/) | Получает предложенный цвет фона объекта Note |
| [get_CreationDate](./get_creationdate/) | Получает дату создания заметки |
| [get_Height](./get_height/) | Получает высоту видимого окна сообщения в пикселях |
| [get_Width](./get_width/) | Получает ширину видимого окна сообщения в пикселях |
| [get_XPosition](./get_xposition/) | Получает расстояние в пикселях от левого края экрана, где пользовательский интерфейс отображает объект Note |
| [get_YPosition](./get_yposition/) | Получает расстояние в пикселях от верхнего края экрана, где пользовательский интерфейс отображает объект Note |
| [GetUnderlyingMessage](./getunderlyingmessage/) | Извлекает базовый объект MapiMessage. |
| [Save (2 overloads)](./save/) | Сохраняет этот MapiNote в указанный поток, используя заданный формат. |
| [set_Color](./set_color/) | Устанавливает предложенный цвет фона объекта Note |
| [set_CreationDate](./set_creationdate/) | Устанавливает дату создания заметки |
| [set_Height](./set_height/) | Устанавливает высоту видимого окна сообщения в пикселях |
| [set_Width](./set_width/) | Устанавливает ширину видимого окна сообщения в пикселях |
| [set_XPosition](./set_xposition/) | Устанавливает расстояние в пикселях от левого края экрана, где пользовательский интерфейс отображает объект Note |
| [set_YPosition](./set_yposition/) | Устанавливает расстояние в пикселях от верхнего края экрана, где пользовательский интерфейс отображает объект Note |

