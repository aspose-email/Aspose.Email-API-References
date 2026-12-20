---
title: "MapiMessage.LoadFromTnef"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiMessage 方法。从 TNEF 格式的流中加载消息，包括 winmail.dat 附件的内容。"
type: docs
weight: 50
url: /zh/net/aspose.email.mapi/mapimessage/loadfromtnef/
---
## LoadFromTnef(Stream) {#loadfromtnef}

从流中以 TNEF 格式加载消息（winmail.dat 附件的内容）。

```csharp
public static MapiMessage LoadFromTnef(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要读取的流。 |

### 返回值

已加载的消息。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null` |
| NotSupportedException | *stream* 不支持读取 |

### 另请参见

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## LoadFromTnef(string) {#loadfromtnef_1}

从文件中以 TNEF 格式加载消息，例如 winmail.dat。

```csharp
public static MapiMessage LoadFromTnef(string fileName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 文件的路径。 |

### 返回值

已加载的消息。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *fileName* 为 `null` 或为空。 |

### 另请参见

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


