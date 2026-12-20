---
title: "MapiContact.GetUnderlyingMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiContact. Получает базовый объект MapiMessage."
type: docs
weight: 150
url: /ru/net/aspose.email.mapi/mapicontact/getunderlyingmessage/
---
## MapiContact.GetUnderlyingMessage method

Получает базовый объект MapiMessage.

```csharp
public MapiMessage GetUnderlyingMessage()
```

### Возвращаемое значение

Объект [`MapiMessage`](../../mapimessage/).

## Примеры

Получает базовое сообщение MAPI из объекта MapiContact и выводит его класс сообщения.

[C#]

```csharp
// Получить базовое сообщение MAPI из объекта MapiContact.
MapiMessage msg = mapiContact.GetUnderlyingMessage();
   
// Выведите класс сообщения MAPI‑сообщения
// Выведет "IPM.Contact".
Console.WriteLine(msg.MessageClass);
```

[Visual Basic]

```csharp
' Retrieve the underlying MAPI message from the MapiContact object
Dim msg As MapiMessage = mapiContact.GetUnderlyingMessage()

' Print out the message class of the MAPI message
' Will output "IPM.Contact"
Console.WriteLine(msg.MessageClass)
```

### См. также

* class [MapiMessage](../../mapimessage/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)


