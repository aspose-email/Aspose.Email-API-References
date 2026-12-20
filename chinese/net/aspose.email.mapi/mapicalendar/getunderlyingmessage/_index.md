---
title: "MapiCalendar.GetUnderlyingMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiCalendar 方法。 检索底层的 MapiMessage 对象"
type: docs
weight: 250
url: /zh/net/aspose.email.mapi/mapicalendar/getunderlyingmessage/
---
## MapiCalendar.GetUnderlyingMessage method

检索底层的 MapiMessage 对象。

```csharp
public MapiMessage GetUnderlyingMessage()
```

### 返回值

该 [`MapiMessage`](../../mapimessage/) 对象。

## 示例

从 MapiCalendar 对象检索底层的 MAPI 消息并打印其消息类。

[C#]

```csharp
// 检索来自 MapiCalendar 对象的底层 MAPI 消息
MapiMessage msg = mapiCalendar.GetUnderlyingMessage();
   
// 打印 MAPI 消息的消息类
// 将输出 "IPM.Appointment"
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

### 另请参见

* class [MapiMessage](../../mapimessage/)
* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)


