---
title: "MapiJournal.GetUnderlyingMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiJournal. Получает базовый объект MapiMessage."
type: docs
weight: 100
url: /ru/net/aspose.email.mapi/mapijournal/getunderlyingmessage/
---
## MapiJournal.GetUnderlyingMessage method

Получает базовый объект MapiMessage.

```csharp
public MapiMessage GetUnderlyingMessage()
```

### Возвращаемое значение

Объект [`MapiMessage`](../../mapimessage/).

## Примеры

Получает базовое сообщение MAPI из объекта MapiJournal и выводит его класс сообщения.

[C#]

```csharp
// Получить базовое сообщение MAPI из объекта MapiJournal
MapiMessage msg = mapiJournal.GetUnderlyingMessage();

// Выведите класс сообщения MAPI‑сообщения
// Выведет "IPM.Activity"
Console.WriteLine(msg.MessageClass);
```

[Visual Basic]

```csharp
' Retrieve the underlying MAPI message from the MapiJournal object
Dim msg As MapiMessage = mapiJournal.GetUnderlyingMessage()

' Print out the message class of the MAPI message
' Will output "IPM.Activity"
Console.WriteLine(msg.MessageClass)
```

### См. также

* class [MapiMessage](../../mapimessage/)
* class [MapiJournal](../)
* namespace [Aspose.Email.Mapi](../../mapijournal/)
* assembly [Aspose.Email](../../../)


