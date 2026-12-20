---
title: "MapiDistributionList.GetUnderlyingMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiDistributionList. Получает базовый объект MapiMessage"
type: docs
weight: 60
url: /ru/net/aspose.email.mapi/mapidistributionlist/getunderlyingmessage/
---
## MapiDistributionList.GetUnderlyingMessage method

Получает базовый объект MapiMessage.

```csharp
public MapiMessage GetUnderlyingMessage()
```

### Возвращаемое значение

Объект [`MapiMessage`](../../mapimessage/).

## Примеры

Получает базовое сообщение MAPI из объекта MapiDistributionList и выводит его класс сообщения.

[C#]

```csharp
// Получить базовое сообщение MAPI из объекта MapiDistributionList
MapiMessage msg = mapiDistributionList.GetUnderlyingMessage();
   
// Выведите класс сообщения MAPI‑сообщения
// Выведет "IPM.DistList"
Console.WriteLine(msg.MessageClass);
```

[Visual Basic]

```csharp
' Retrieve the underlying MAPI message from the MapiDistributionList object
Dim msg As MapiMessage = mapiDistributionList.GetUnderlyingMessage()

' Print out the message class of the MAPI message
' Will output "IPM.DistList"
Console.WriteLine(msg.MessageClass)
```

### См. также

* class [MapiMessage](../../mapimessage/)
* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)


