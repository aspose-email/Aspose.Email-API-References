---
title: "MapiMessage.DestroyAttachments"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiMessage 方法。删除 MSG 文件中的所有附件并覆盖文件。附件未被读取，这比 RemoveAttachments 更快。"
type: docs
weight: 460
url: /zh/net/aspose.email.mapi/mapimessage/destroyattachments/
---
## MapiMessage.DestroyAttachments method

删除 MSG 文件中的所有附件并覆盖文件。附件未被读取，这比 [`RemoveAttachments`](../removeattachments/) 更快。

```csharp
public static void DestroyAttachments(string path)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| path | 字符串 | MSG 文件的路径。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *path* 为 `null`。 |
| ArgumentException | *path* 为空。 |

## 示例

此示例在不读取附件的情况下删除 MSG 文件的附件。

[C#]

```csharp
MapiMessage.DestroyAttachments(@"c:\messages\message.msg");
```

[Visual Basic]

```csharp
MapiMessage.DestroyAttachments("c:\messages\message.msg")
```

### 另请参见

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


