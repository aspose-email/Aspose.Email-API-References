---
title: "MapiCalendar.GetUnderlyingMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiCalendar. Получает базовый объект MapiMessage"
type: docs
weight: 250
url: /ru/net/aspose.email.mapi/mapicalendar/getunderlyingmessage/
---
## MapiCalendar.GetUnderlyingMessage method

Получает базовый объект MapiMessage.

```csharp
public MapiMessage GetUnderlyingMessage()
```

### Возвращаемое значение

Объект [`MapiMessage`](../../mapimessage/).

## Примеры

Получает базовое сообщение MAPI из объекта MapiCalendar и выводит его класс сообщения.

[C#]

```csharp
// Получить базовое сообщение MAPI из объекта MapiCalendar
MapiMessage msg = mapiCalendar.GetUnderlyingMessage();
   
// Выведите класс сообщения MAPI‑сообщения
// Выведет "IPM.Appointment"
Console.WriteLine(msg.MessageClass);
```

[Visual Basic]

```csharp
' Retrieve the underlying MAPI message from the MapiCalendar object
Dim msg As MapiMessage = mapiCalendar.GetUnderlyingMessage()

' Print out the message class of the MAPI message
' Will output "IPM.Appointment"
Console.WriteLine(msg.MessageClass)
```

### См. также

* class [MapiMessage](../../mapimessage/)
* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)


