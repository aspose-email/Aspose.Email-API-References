---
title: "委托 MessageAcceptanceCallback"
second_title: "Aspose.Email 的 .NET API 参考"
description: "表示决定是否在转换中包含消息的方法"
type: docs
weight: 18040
url: /zh/net/aspose.email/messageacceptancecallback/
---
## MessageAcceptanceCallback delegate

表示决定消息是否包含在转换中的方法。

```csharp
public delegate bool MessageAcceptanceCallback(MapiMessage mapiMessage);
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mapiMessage | MapiMessage | [`MapiMessage`](../../aspose.email.mapi/mapimessage/) 用于检查。 |

### 返回值

`true` 表示转换消息；`false` 表示跳过。

### 另请参见

* class [MapiMessage](../../aspose.email.mapi/mapimessage/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


