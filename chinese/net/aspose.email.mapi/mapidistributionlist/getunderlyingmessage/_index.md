---
title: "MapiDistributionList.GetUnderlyingMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiDistributionList 方法。检索底层的 MapiMessage 对象"
type: docs
weight: 60
url: /zh/net/aspose.email.mapi/mapidistributionlist/getunderlyingmessage/
---
## MapiDistributionList.GetUnderlyingMessage method

检索底层的 MapiMessage 对象。

```csharp
public MapiMessage GetUnderlyingMessage()
```

### 返回值

该 [`MapiMessage`](../../mapimessage/) 对象。

## 示例

从 MapiDistributionList 对象检索底层 MAPI 消息并打印其消息类。

[C#]

```csharp
// 检索来自 MapiDistributionList 对象的底层 MAPI 消息
MapiMessage msg = mapiDistributionList.GetUnderlyingMessage();
   
// 打印 MAPI 消息的消息类
// 将输出 "IPM.DistList"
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

### 另请参见

* class [MapiMessage](../../mapimessage/)
* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)


