---
title: "类 MapiObjectProperty"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiObjectProperty 类。嵌入在附件中的对象，例如附加的 Outlook 消息或 OLE 文档。"
type: docs
weight: 17500
url: /zh/net/aspose.email.mapi/mapiobjectproperty/
---
## MapiObjectProperty class

嵌入在附件中的对象，例如附加的 Outlook 消息或 OLE 文档。

```csharp
public class MapiObjectProperty : MapiProperty
```

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [Data](../../aspose.email.mapi/mapiproperty/data/) { get; } | 获取属性的字节值。 |
| virtual [DataType](../../aspose.email.mapi/mapiproperty/datatype/) { get; } | 获取属性的数据类型：[`Tag`](../mapiproperty/tag/) 的低位 16 位。 |
| [Descriptor](../../aspose.email.mapi/mapiproperty/descriptor/) { get; } | 获取属性的描述符。 |
| [DocumentName](../../aspose.email.mapi/mapiobjectproperty/documentname/) { get; } | 获取嵌入文档的名称。 |
| virtual [Identifier](../../aspose.email.mapi/mapiproperty/identifier/) { get; } | 获取属性 ID：[`Tag`](../mapiproperty/tag/) 的高位 16 位。 |
| [IsNamed](../../aspose.email.mapi/mapiproperty/isnamed/) { get; } | 获取一个值，指示该属性是否为命名属性。 |
| [IsOutlookMessage](../../aspose.email.mapi/mapiobjectproperty/isoutlookmessage/) { get; } | 获取一个值，指示该对象是否为 Outlook 消息。 |
| virtual [IsSigned](../../aspose.email.mapi/mapiproperty/issigned/) { get; set; } | 获取或设置一个值，指示该值是否为有符号数。 |
| [MVEntries](../../aspose.email.mapi/mapiproperty/mventries/) { get; } | 获取多值属性的值。 |
| virtual [Name](../../aspose.email.mapi/mapiproperty/name/) { get; } | 获取属性的名称。 |
| [OleDocumentFormat](../../aspose.email.mapi/mapiobjectproperty/oledocumentformat/) { get; } | 获取嵌入 OLE 文档的格式，例如 Word 文档或 Excel 工作表。 |
| [Properties](../../aspose.email.mapi/mapiobjectproperty/properties/) { get; } | 获取嵌入对象的 MAPI 属性。 |
| virtual [PropertyTagName](../../aspose.email.mapi/mapiproperty/propertytagname/) { get; } | 获取属性标签的名称，例如 `PR_SUBJECT`（如果已知）。 |
| virtual [Tag](../../aspose.email.mapi/mapiproperty/tag/) { get; } | 获取属性的标签：高位 16 位为属性 ID，低位 16 位为数据类型。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [GetBoolean](../../aspose.email.mapi/mapiproperty/getboolean/)() | 获取布尔值。 |
| virtual [GetCurrency](../../aspose.email.mapi/mapiproperty/getcurrency/)() | 获取货币属性的值。 |
| virtual [GetDateTime](../../aspose.email.mapi/mapiproperty/getdatetime/)() | 获取日期时间（PT_SYSTIME）属性的值。 |
| virtual [GetDouble](../../aspose.email.mapi/mapiproperty/getdouble/)() | 获取 64 位浮点数值。 |
| virtual [GetFloat](../../aspose.email.mapi/mapiproperty/getfloat/)() | 获取 32 位浮点数值。 |
| virtual [GetFloatingDate](../../aspose.email.mapi/mapiproperty/getfloatingdate/)() | 获取浮动日期（PT_APPTIME）属性的值：自 1899 年 12 月 30 日起的天数。 |
| virtual [GetGuid](../../aspose.email.mapi/mapiproperty/getguid/)() | 获取 GUID 值。 |
| virtual [GetInt32](../../aspose.email.mapi/mapiproperty/getint32/)() | 获取 32 位整数值。 |
| virtual [GetLong](../../aspose.email.mapi/mapiproperty/getlong/)() | 获取 64 位整数值。 |
| virtual [GetShort](../../aspose.email.mapi/mapiproperty/getshort/)() | 获取 16 位整数值。 |
| virtual [GetString](../../aspose.email.mapi/mapiproperty/getstring/)() | 获取字符串值。 |
| virtual [GetString](../../aspose.email.mapi/mapiproperty/getstring/)(int) | 获取字符串值，使用指定代码页解码 ANSI 字符串。 |
| [GetValue](../../aspose.email.mapi/mapiproperty/getvalue/)() | 获取与数据类型匹配的 .NET 类型对象的值。 |
| [ToMapiMessage](../../aspose.email.mapi/mapiobjectproperty/tomapimessage/)() | 获取嵌入的 Outlook 消息。 |
| override [ToString](../../aspose.email.mapi/mapiproperty/tostring/)() | 返回表示该属性的字符串。 |

## 备注

由 [`ObjectData`](../mapiattachment/objectdata/) 返回。对于附加的消息，[`IsOutlookMessage`](./isoutlookmessage/) 为 `true`，且 [`ToMapiMessage`](./tomapimessage/) 返回它。

### 另请参见

* class [MapiProperty](../mapiproperty/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


