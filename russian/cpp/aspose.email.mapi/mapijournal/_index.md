---
title: "Класс Aspose::Email::Mapi::MapiJournal"
linktitle: "MapiJournal"
articleTitle: "MapiJournal"
second_title: "Aspose.Email for C++"
description: "Представляет элемент журнала MAPI."
type: docs
weight: 10
url: /ru/cpp/aspose.email.mapi/mapijournal/
---

## MapiJournal class

**Inherits:** Aspose::Email::Mapi::MapiMessageItemBase

Представляет элемент журнала MAPI.

Этот класс служит обёрткой для MapiMessage, упрощая процесс обработки информации журнала из свойств MAPI. Он предоставляет более интуитивный интерфейс для доступа и манипулирования данными журнала внутри сообщения MAPI.

В следующем примере показано, как получить объект MapiJournal из MapiMessage.

```csharp
var msg = MapiMessage.Load("journal.msg");
 
// Проверьте, является ли загруженное сообщение поддерживаемым типом журнала
if (msg.SupportedType == MapiItemType.Journal)
{
 // Преобразуйте сообщение MAPI в объект MapiJournal
    var mapiJournal = (MapiJournal)msg.ToMapiMessageItem();
 
 // Отобразите некоторую информацию журнала
    Console.WriteLine(mapiJournal.StartTime);
    Console.WriteLine(mapiJournal.Description);
}
```

```vb
Dim msg = MapiMessage.Load("journal.msg")
 
' Check if the loaded message is a supported journal type
If msg.SupportedType = MapiItemType.Journal Then
    ' Convert the MAPI message to a MapiJournal object
    Dim mapiJournal = DirectCast(msg.ToMapiMessageItem(), MapiJournal)
 
 ' Display some journal info
    Console.WriteLine(mapiJournal.StartTime)
    Console.WriteLine(mapiJournal.Description)
End If
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiJournal (3 overloads)](./mapijournal/) | Инициализирует новый экземпляр класса MapiJournal. |

## Методы

| Имя | Описание |
| --- | --- |
| [ConvertToMapiMessage](./converttomapimessage/) | Преобразует объект журнала в сообщение MAPI |
| [get_BriefDescription](./get_briefdescription/) | Получает краткое описание действия, которое записывается. |
| [get_Description](./get_description/) | Получает описание действия, которое записывается. |
| [get_DocumentStatus](./get_documentstatus/) | Получает статус документа. |
| [get_Duration](./get_duration/) | Получает продолжительность действия. |
| [get_EndTime](./get_endtime/) | Получает время завершения действия. |
| [get_Flags](./get_flags/) | Получает флаги, содержащие метаданные об объекте Journal. |
| [get_StartTime](./get_starttime/) | Получает время начала действия. |
| [GetUnderlyingMessage](./getunderlyingmessage/) | Извлекает базовый объект MapiMessage. |
| [Save (2 overloads)](./save/) | Сохраняет указанный поток. |
| [set_BriefDescription](./set_briefdescription/) | Устанавливает краткое описание действия, которое записывается. |
| [set_Description](./set_description/) | Устанавливает описание действия, которое записывается. |
| [set_DocumentStatus](./set_documentstatus/) | Устанавливает статус документа. |
| [set_EndTime](./set_endtime/) | Устанавливает время завершения действия. |
| [set_Flags](./set_flags/) | Устанавливает флаги, содержащие метаданные об объекте Journal. |
| [set_StartTime](./set_starttime/) | Устанавливает время начала действия. |

