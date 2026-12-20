---
title: "MapiNote.GetUnderlyingMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiNote 方法。检索底层的 MapiMessage 对象"
type: docs
weight: 90
url: /zh/net/aspose.email.mapi/mapinote/getunderlyingmessage/
---
## MapiNote.GetUnderlyingMessage method

检索底层的 MapiMessage 对象。

```csharp
public MapiMessage GetUnderlyingMessage()
```

### 返回值

该 [`MapiMessage`](../../mapimessage/) 对象。

## 示例

从 MapiNote 对象检索底层的 MAPI 消息并打印其消息类。

[C#]

```csharp
// 从 MapiNote 对象检索底层的 MAPI 消息
MapiMessage msg = mapiNote.GetUnderlyingMessage();
   
// 打印 MAPI 消息的消息类
// 将输出 "IPM.StickyNote"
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

### 另请参见

* class [MapiMessage](../../mapimessage/)
* class [MapiNote](../)
* namespace [Aspose.Email.Mapi](../../mapinote/)
* assembly [Aspose.Email](../../../)


