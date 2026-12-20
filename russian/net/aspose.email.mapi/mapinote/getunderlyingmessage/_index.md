---
title: "MapiNote.GetUnderlyingMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiNote. Получает базовый объект MapiMessage"
type: docs
weight: 90
url: /ru/net/aspose.email.mapi/mapinote/getunderlyingmessage/
---
## MapiNote.GetUnderlyingMessage method

Получает базовый объект MapiMessage.

```csharp
public MapiMessage GetUnderlyingMessage()
```

### Возвращаемое значение

Объект [`MapiMessage`](../../mapimessage/).

## Примеры

Получает базовое сообщение MAPI из объекта MapiNote и выводит его класс сообщения.

[C#]

```csharp
// Получить базовое сообщение MAPI из объекта MapiNote
MapiMessage msg = mapiNote.GetUnderlyingMessage();
   
// Выведите класс сообщения MAPI‑сообщения
// Выведет "IPM.StickyNote"
Console.WriteLine(msg.MessageClass);
```

[Visual Basic]

```csharp
' Retrieve the underlying MAPI message from the MapiNote object
Dim msg As MapiMessage = mapiNote.GetUnderlyingMessage()

' Print out the message class of the MAPI message
' Will output "IPM.StickyNote"
Console.WriteLine(msg.MessageClass)
```

### См. также

* class [MapiMessage](../../mapimessage/)
* class [MapiNote](../)
* namespace [Aspose.Email.Mapi](../../mapinote/)
* assembly [Aspose.Email](../../../)


