---
title: "MapiTask.GetUnderlyingMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "MapiTask метод. Получает вложенный объект MapiMessage"
type: docs
weight: 240
url: /ru/net/aspose.email.mapi/mapitask/getunderlyingmessage/
---
## MapiTask.GetUnderlyingMessage method

Получает базовый объект MapiMessage.

```csharp
public MapiMessage GetUnderlyingMessage()
```

### Возвращаемое значение

Объект [`MapiMessage`](../../mapimessage/).

## Примеры

Извлекает вложенное MAPI‑сообщение из объекта MapiTask и выводит его класс сообщения.

[C#]

```csharp
// Извлеките вложенное MAPI‑сообщение из объекта MapiTask
MapiMessage msg = mapiTask.GetUnderlyingMessage();
   
// Выведите класс сообщения MAPI‑сообщения
// Выведет "IPM.Task"
Console.WriteLine(msg.MessageClass);
```

[Visual Basic]

```csharp
' Retrieve the underlying MAPI message from the MapiTask object
Dim msg As MapiMessage = mapiTask.GetUnderlyingMessage()

' Print out the message class of the MAPI message
' Will output "IPM.Task"
Console.WriteLine(msg.MessageClass)
```

### См. также

* class [MapiMessage](../../mapimessage/)
* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)


