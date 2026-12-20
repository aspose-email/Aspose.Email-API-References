---
title: "MapiJournal.GetUnderlyingMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiJournal 方法。检索底层的 MapiMessage 对象"
type: docs
weight: 100
url: /zh/net/aspose.email.mapi/mapijournal/getunderlyingmessage/
---
## MapiJournal.GetUnderlyingMessage method

检索底层的 MapiMessage 对象。

```csharp
public MapiMessage GetUnderlyingMessage()
```

### 返回值

该 [`MapiMessage`](../../mapimessage/) 对象。

## 示例

从 MapiJournal 对象检索底层的 MAPI 消息并打印其消息类。

[C#]

```csharp
// 检索 MapiJournal 对象中的底层 MAPI 消息
MapiMessage msg = mapiJournal.GetUnderlyingMessage();

// 打印 MAPI 消息的消息类
// 将输出 "IPM.Activity"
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

### 另请参见

* class [MapiMessage](../../mapimessage/)
* class [MapiJournal](../)
* namespace [Aspose.Email.Mapi](../../mapijournal/)
* assembly [Aspose.Email](../../../)


