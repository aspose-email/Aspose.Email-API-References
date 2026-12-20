---
title: "类 MapiProperty"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiProperty 类。MAPI 属性是通过标签标识的值，包含属性 ID 和数据类型"
type: docs
weight: 17520
url: /zh/net/aspose.email.mapi/mapiproperty/
---
## MapiProperty class

MAPI 属性：通过标签标识的值，包含属性 ID 和数据类型。

```csharp
public class MapiProperty
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiProperty](mapiproperty/#constructor_2)(long) | 初始化 `MapiProperty` 类的新实例，不带值。 |
| [MapiProperty](mapiproperty/#constructor_3)(long, byte[]) | 初始化 `MapiProperty` 类的新实例，使用二进制值。 |
| [MapiProperty](mapiproperty/#constructor_5)(long, IList&lt;object&gt;) | 初始化 `MapiProperty` 类的新实例，使用多个值，适用于多值 (PT_MV_*) 属性。 |
| [MapiProperty](mapiproperty/#constructor)(PidLidPropertyDescriptor, object) | 根据属性描述符初始化 `MapiProperty` 类的新实例。 |
| [MapiProperty](mapiproperty/#constructor_1)(PidTagPropertyDescriptor, object) | 根据属性描述符初始化 `MapiProperty` 类的新实例。 |
| [MapiProperty](mapiproperty/#constructor_4)(long, long, byte[]) | 初始化 `MapiProperty` 类的新实例，使用二进制值和签名标志。 |
| [MapiProperty](mapiproperty/#constructor_6)(string, long, long, byte[]) | 初始化 `MapiProperty` 类的新实例，使用名称、二进制值和签名标志。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [Data](../../aspose.email.mapi/mapiproperty/data/) { get; } | 获取属性的字节值。 |
| virtual [DataType](../../aspose.email.mapi/mapiproperty/datatype/) { get; } | 获取属性的数据类型：[`Tag`](./tag/) 的低位 16 位。 |
| [Descriptor](../../aspose.email.mapi/mapiproperty/descriptor/) { get; } | 获取属性的描述符。 |
| virtual [Identifier](../../aspose.email.mapi/mapiproperty/identifier/) { get; } | 获取属性 ID：[`Tag`](./tag/) 的高位 16 位。 |
| [IsNamed](../../aspose.email.mapi/mapiproperty/isnamed/) { get; } | 获取一个值，指示该属性是否为命名属性。 |
| virtual [IsSigned](../../aspose.email.mapi/mapiproperty/issigned/) { get; set; } | 获取或设置一个值，指示该值是否为有符号数。 |
| [MVEntries](../../aspose.email.mapi/mapiproperty/mventries/) { get; } | 获取多值属性的值。 |
| virtual [Name](../../aspose.email.mapi/mapiproperty/name/) { get; } | 获取属性的名称。 |
| virtual [PropertyTagName](../../aspose.email.mapi/mapiproperty/propertytagname/) { get; } | 获取属性标签的名称，例如 `PR_SUBJECT`（如果已知）。 |
| virtual [Tag](../../aspose.email.mapi/mapiproperty/tag/) { get; } | 获取属性的标签：高位 16 位为属性 ID，低位 16 位为数据类型。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [CreateMapiPropertyFromBytes](../../aspose.email.mapi/mapiproperty/createmapipropertyfrombytes/)(long, byte[]) | 创建具有二进制值的属性。 |
| static [CreateMapiPropertyFromDateTime](../../aspose.email.mapi/mapiproperty/createmapipropertyfromdatetime/)(long, DateTime) | 创建具有日期时间值的属性。 |
| static [CreateMapiPropertyFromLong](../../aspose.email.mapi/mapiproperty/createmapipropertyfromlong/#createmapipropertyfromlong)(long, long) | 创建具有整数值的属性。 |
| static [CreateMapiPropertyFromLong](../../aspose.email.mapi/mapiproperty/createmapipropertyfromlong/#createmapipropertyfromlong_1)(long, long, long) | 创建具有整数值和签名标志的属性。 |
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
| virtual [GetString](../../aspose.email.mapi/mapiproperty/getstring/#getstring)() | 获取字符串值。 |
| virtual [GetString](../../aspose.email.mapi/mapiproperty/getstring/#getstring_1)(int) | 获取字符串值，使用指定代码页解码 ANSI 字符串。 |
| [GetValue](../../aspose.email.mapi/mapiproperty/getvalue/)() | 获取与数据类型匹配的 .NET 类型对象的值。 |
| override [ToString](../../aspose.email.mapi/mapiproperty/tostring/)() | 返回表示该属性的字符串。 |

## 备注

该值以字节形式保存在 [`Data`](./data/) 中。可使用类型化的获取器读取，例如 [`GetString`](./getstring/)、[`GetInt32`](./getint32/) 或 [`GetDateTime`](./getdatetime/)，或使用 [`GetValue`](./getvalue/)，它返回匹配的 .NET 类型对象。

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


