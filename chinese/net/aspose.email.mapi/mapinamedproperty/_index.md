---
title: "类 MapiNamedProperty"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiNamedProperty 类。命名属性是通过属性集 GUID 和名称或数值 ID 而不是固定标签来标识的 MAPI 属性"
type: docs
weight: 17470
url: /zh/net/aspose.email.mapi/mapinamedproperty/
---
## MapiNamedProperty class

命名属性：一种通过属性集 GUID 和名称或数值 ID 而非固定标签来标识的 MAPI 属性。

```csharp
public sealed class MapiNamedProperty : MapiProperty
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiNamedProperty](mapinamedproperty/#constructor)() | 初始化一个新的 `MapiNamedProperty` 类实例。 |
| [MapiNamedProperty](mapinamedproperty/#constructor_1)(INamedPropertyTagProvider, PidLidPropertyDescriptor, object) | 从具有数值 ID 的属性描述符初始化一个新的 `MapiNamedProperty` 类实例。 |
| [MapiNamedProperty](mapinamedproperty/#constructor_2)(INamedPropertyTagProvider, PidNamePropertyDescriptor, object) | 从具有字符串名称的属性描述符初始化一个新的 `MapiNamedProperty` 类实例。 |
| [MapiNamedProperty](mapinamedproperty/#constructor_3)(long, long, Guid, byte[]) | 为通过数值 ID 标识的属性初始化一个新的 `MapiNamedProperty` 类实例。 |
| [MapiNamedProperty](mapinamedproperty/#constructor_4)(long, string, Guid, byte[]) | 为通过字符串名称标识的属性初始化一个新的 `MapiNamedProperty` 类实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [Data](../../aspose.email.mapi/mapiproperty/data/) { get; } | 获取属性的字节值。 |
| virtual [DataType](../../aspose.email.mapi/mapiproperty/datatype/) { get; } | 获取属性的数据类型：[`Tag`](../mapiproperty/tag/) 的低位 16 位。 |
| [Descriptor](../../aspose.email.mapi/mapiproperty/descriptor/) { get; } | 获取属性的描述符。 |
| [Guid](../../aspose.email.mapi/mapinamedproperty/guid/) { get; } | 获取属性所属属性集的 GUID。 |
| virtual [Identifier](../../aspose.email.mapi/mapiproperty/identifier/) { get; } | 获取属性 ID：[`Tag`](../mapiproperty/tag/) 的高位 16 位。 |
| [IsNamed](../../aspose.email.mapi/mapiproperty/isnamed/) { get; } | 获取一个值，指示该属性是否为命名属性。 |
| virtual [IsSigned](../../aspose.email.mapi/mapiproperty/issigned/) { get; set; } | 获取或设置一个值，指示该值是否为有符号数。 |
| [Kind](../../aspose.email.mapi/mapinamedproperty/kind/) { get; } | 获取属性在其属性集中的标识方式：0 表示使用数值 ID，1 表示使用字符串名称。 |
| [MVEntries](../../aspose.email.mapi/mapiproperty/mventries/) { get; } | 获取多值属性的值。 |
| virtual [Name](../../aspose.email.mapi/mapiproperty/name/) { get; } | 获取属性的名称。 |
| [NameId](../../aspose.email.mapi/mapinamedproperty/nameid/) { get; } | 获取属性的名称，或在 [`Kind`](./kind/) 为 0 时以十六进制表示的数值 ID。 |
| [Oom](../../aspose.email.mapi/mapinamedproperty/oom/) { get; } | 获取 Outlook 对象模型中属性的名称（如果有）；否则返回空字符串。 |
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
| override [ToString](../../aspose.email.mapi/mapiproperty/tostring/)() | 返回表示该属性的字符串。 |

## 备注

在消息内部，命名属性存储在消息分配的标签下。使用 [`Guid`](./guid/)、[`Kind`](./kind/) 和 [`NameId`](./nameid/) 读取属性的标识。

### 另请参见

* class [MapiProperty](../mapiproperty/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


