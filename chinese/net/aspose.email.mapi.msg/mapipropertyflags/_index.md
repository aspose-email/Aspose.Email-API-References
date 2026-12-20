---
title: "枚举 MapiPropertyFlags"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.Msg.MapiPropertyFlags 枚举。表示可以在 MAPI 属性上设置的标志"
type: docs
weight: 17770
url: /zh/net/aspose.email.mapi.msg/mapipropertyflags/
---
## MapiPropertyFlags enumeration

表示可在 MAPI 属性上设置的标志。

```csharp
[Flags]
public enum MapiPropertyFlags
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| PROPATTR_MANDATORY | `1` | 如果此标志对属性设置，则该属性不得从 .msg 文件中删除（无论其位于哪个存储），并且实现必须在任何尝试删除时返回错误。此标志在实现依赖该属性一旦写入 .msg 文件后始终存在的情况下设置。 |
| PROPATTR_READABLE | `2` | 如果此标志未对属性设置，则该属性不得从 .msg 文件中读取，且实现必须在任何尝试读取时返回错误。除非有实现特定原因阻止从 .msg 文件读取属性，否则此标志会在所有属性上设置。 |
| PROPATTR_WRITABLE | `4` | 如果此标志未对属性设置，则该属性不得被修改或删除，且实现必须在任何尝试进行此操作时返回错误。此标志在实现依赖属性可写的情况下设置。 |

### 另请参见

* namespace [Aspose.Email.Mapi.Msg](../../aspose.email.mapi.msg/)
* assembly [Aspose.Email](../../)


