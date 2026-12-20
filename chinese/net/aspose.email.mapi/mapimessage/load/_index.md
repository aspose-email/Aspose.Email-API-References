---
title: "MapiMessage.Load"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiMessage 方法。从文件加载消息"
type: docs
weight: 40
url: /zh/net/aspose.email.mapi/mapimessage/load/
---
## Load(string) {#load_2}

从文件加载消息。

```csharp
public static MapiMessage Load(string fileName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 文件的路径。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *fileName* 为 `null` 或为空。 |
| [FormatNotSupportedException](../../../aspose.email/formatnotsupportedexception/) | 数据不是受支持的消息格式。 |
| NotSupportedException | 流不支持读取。 |

### 另请参见

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream) {#load}

从流加载消息。

```csharp
public static MapiMessage Load(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要读取的流。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| [FormatNotSupportedException](../../../aspose.email/formatnotsupportedexception/) | 数据不是受支持的消息格式。 |
| NotSupportedException | 流不支持读取。 |

### 另请参见

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream, LoadOptions) {#load_1}

使用指定的选项从流加载消息。

```csharp
public static MapiMessage Load(Stream stream, LoadOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要读取的流。 |
| options | LoadOptions | 加载的选项。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| [FormatNotSupportedException](../../../aspose.email/formatnotsupportedexception/) | 数据不是受支持的消息格式。 |
| NotSupportedException | 流不支持读取。 |

### 另请参见

* class [LoadOptions](../../../aspose.email/loadoptions/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## Load(string, LoadOptions) {#load_3}

使用指定的选项从文件加载消息。

```csharp
public static MapiMessage Load(string fileName, LoadOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 文件的路径。 |
| options | LoadOptions | 加载的选项。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *fileName* 为 `null` 或为空。 |
| [FormatNotSupportedException](../../../aspose.email/formatnotsupportedexception/) | 数据不是受支持的消息格式。 |
| NotSupportedException | 流不支持读取。 |

### 另请参见

* class [LoadOptions](../../../aspose.email/loadoptions/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


