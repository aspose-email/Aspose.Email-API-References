---
title: "类 PropertyDescriptor"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.PropertyDescriptor 类。属性描述符的基类，表示 MAPI 属性的标识和数据类型"
type: docs
weight: 17980
url: /zh/net/aspose.email.mapi/propertydescriptor/
---
## PropertyDescriptor class

属性描述符的基类：MAPI 属性的标识和数据类型。

```csharp
public abstract class PropertyDescriptor : IEquatable<PropertyDescriptor>
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [CanonicalName](../../aspose.email.mapi/propertydescriptor/canonicalname/) { get; } | 获取属性的规范名称，如 [MS-OXPROPS] 所示。前缀指示属性的标识方式：`PidLid` 通过属性集内的数值 ID，`PidName` 通过属性集内的字符串名称，`PidTag` 通过固定的 16 位 ID。 |
| [DataType](../../aspose.email.mapi/propertydescriptor/datatype/) { get; } | 获取属性值的数据类型。 |
| [MultipleValuesDataType](../../aspose.email.mapi/propertydescriptor/multiplevaluesdatatype/) { get; } | 获取指示属性是否为多值的值。 |
| [Name](../../aspose.email.mapi/propertydescriptor/name/) { get; } | 获取属性的别名，例如 `PR_SUBJECT`，或已命名属性的名称。 |
| static [Use8BitStringAsUnicode](../../aspose.email.mapi/propertydescriptor/use8bitstringasunicode/) { get; set; } | 获取或设置一个值，指示是否将 `String8`（ANSI）值读取为 `String`（Unicode）。默认值为 `true`。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [GetInstance](../../aspose.email.mapi/propertydescriptor/getinstance/#getinstance_4)(MapiProperty) | 获取 MAPI 属性的描述符。 |
| static [Parse](../../aspose.email.mapi/propertydescriptor/parse/)(string) | 从其字符串形式创建描述符，该字符串由 `ToString` 返回，例如 `Tag:'PidTagSubject':0x37:String`。 |
| abstract [Equals](../../aspose.email.mapi/propertydescriptor/equals/#equals)(PropertyDescriptor) | 确定指定的描述符是否描述相同的属性。 |
| static [GetInstance](../../aspose.email.mapi/propertydescriptor/getinstance/#getinstance_3)(long) | 通过标签获取已标记属性的描述符。 |
| static [GetInstance](../../aspose.email.mapi/propertydescriptor/getinstance/#getinstance_2)(int, PropertyDataType) | 通过 ID 和数据类型获取已标记属性的描述符。 |
| static [GetInstance](../../aspose.email.mapi/propertydescriptor/getinstance/#getinstance)(long, PropertyDataType, Guid) | 通过数值 ID（LID）获取已命名属性的描述符。 |
| static [GetInstance](../../aspose.email.mapi/propertydescriptor/getinstance/#getinstance_1)(string, PropertyDataType, Guid) | 通过名称获取已命名属性的描述符。 |
| [operator ==](../../aspose.email.mapi/propertydescriptor/op_equality/) | 确定指定的对象是否相互相等。 |
| [operator !=](../../aspose.email.mapi/propertydescriptor/op_inequality/) | 确定指定的对象是否相互不相等。 |

## 备注

对已标记属性使用 [`PidTagPropertyDescriptor`](../pidtagpropertydescriptor/)，对已命名属性使用 [`PidLidPropertyDescriptor`](../pidlidpropertydescriptor/) 或 [`PidNamePropertyDescriptor`](../pidnamepropertydescriptor/)。已知属性的描述符在 [`KnownPropertyList`](../knownpropertylist/) 中定义。

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


