---
title: "MapiContact.GetUnderlyingMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiContact 方法。检索底层的 MapiMessage 对象。"
type: docs
weight: 150
url: /zh/net/aspose.email.mapi/mapicontact/getunderlyingmessage/
---
## MapiContact.GetUnderlyingMessage method

检索底层的 MapiMessage 对象。

```csharp
public MapiMessage GetUnderlyingMessage()
```

### 返回值

该 [`MapiMessage`](../../mapimessage/) 对象。

## 示例

从 MapiContact 对象检索底层的 MAPI 消息并输出其消息类。

[C#]

```csharp
// 从 MapiContact 对象检索底层的 MAPI 消息。
MapiMessage msg = mapiContact.GetUnderlyingMessage();
   
// 打印 MAPI 消息的消息类
// 将输出 "IPM.Contact"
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

### 另请参见

* class [MapiMessage](../../mapimessage/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)


