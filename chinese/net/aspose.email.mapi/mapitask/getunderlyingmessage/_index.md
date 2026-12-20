---
title: "MapiTask.GetUnderlyingMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiTask 方法。检索底层的 MapiMessage 对象"
type: docs
weight: 240
url: /zh/net/aspose.email.mapi/mapitask/getunderlyingmessage/
---
## MapiTask.GetUnderlyingMessage method

检索底层的 MapiMessage 对象。

```csharp
public MapiMessage GetUnderlyingMessage()
```

### 返回值

该 [`MapiMessage`](../../mapimessage/) 对象。

## 示例

从 MapiTask 对象检索底层 MAPI 消息并打印其消息类。

[C#]

```csharp
// 从 MapiTask 对象检索底层 MAPI 消息
MapiMessage msg = mapiTask.GetUnderlyingMessage();
   
// 打印 MAPI 消息的消息类
// 将输出 "IPM.Task"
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

### 另请参见

* class [MapiMessage](../../mapimessage/)
* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)


