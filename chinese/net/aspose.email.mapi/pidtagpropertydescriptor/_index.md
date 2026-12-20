---
title: "类 PidTagPropertyDescriptor"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.PidTagPropertyDescriptor 类。描述带标签的属性，即具有固定 16 位 ID 和 16 位数据类型的属性。"
type: docs
weight: 17960
url: /zh/net/aspose.email.mapi/pidtagpropertydescriptor/
---
## PidTagPropertyDescriptor class

描述带标签的属性：具有固定 16 位 ID 和 16 位数据类型的属性。

```csharp
public class PidTagPropertyDescriptor : PropertyDescriptor
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [PidTagPropertyDescriptor](pidtagpropertydescriptor/#constructor_1)(long) | 初始化 `PidTagPropertyDescriptor` 类的新实例。 |
| [PidTagPropertyDescriptor](pidtagpropertydescriptor/#constructor)(int, PropertyDataType) | 初始化 `PidTagPropertyDescriptor` 类的新实例。 |
| [PidTagPropertyDescriptor](pidtagpropertydescriptor/#constructor_2)(string, int, PropertyDataType) | 初始化 `PidTagPropertyDescriptor` 类的新实例。 |
| [PidTagPropertyDescriptor](pidtagpropertydescriptor/#constructor_4)(string, string, long) | 初始化 `PidTagPropertyDescriptor` 类的新实例。 |
| [PidTagPropertyDescriptor](pidtagpropertydescriptor/#constructor_3)(string, string, int, PropertyDataType) | 初始化 `PidTagPropertyDescriptor` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [CanonicalName](../../aspose.email.mapi/propertydescriptor/canonicalname/) { get; } | 获取属性的规范名称，如 [MS-OXPROPS] 所示。前缀指示属性的标识方式：`PidLid` 通过属性集内的数值 ID，`PidName` 通过属性集内的字符串名称，`PidTag` 通过固定的 16 位 ID。 |
| [DataType](../../aspose.email.mapi/propertydescriptor/datatype/) { get; } | 获取属性值的数据类型。 |
| [Id](../../aspose.email.mapi/pidtagpropertydescriptor/id/) { get; } | 获取属性的 16 位 ID。 |
| [MultipleValuesDataType](../../aspose.email.mapi/propertydescriptor/multiplevaluesdatatype/) { get; } | 获取指示属性是否为多值的值。 |
| [Name](../../aspose.email.mapi/propertydescriptor/name/) { get; } | 获取属性的别名，例如 `PR_SUBJECT`，或已命名属性的名称。 |
| [Tag](../../aspose.email.mapi/pidtagpropertydescriptor/tag/) { get; } | 获取属性的标签：高位 16 位的 ID 和低位 16 位的数据类型。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [Equals](../../aspose.email.mapi/pidtagpropertydescriptor/equals/#equals_1)(object) | 确定指定的对象是否等于此描述符。 |
| override [Equals](../../aspose.email.mapi/pidtagpropertydescriptor/equals/#equals)(PropertyDescriptor) | 确定指定的描述符是否描述相同的属性。 |
| override [GetHashCode](../../aspose.email.mapi/pidtagpropertydescriptor/gethashcode/)() | 返回描述符的哈希码。 |
| override [ToString](../../aspose.email.mapi/pidtagpropertydescriptor/tostring/)() | 返回描述属性的字符串，采用 [`Parse`](../propertydescriptor/parse/) 可接受的形式。 |
| [operator ==](../../aspose.email.mapi/pidtagpropertydescriptor/op_equality/) | 确定指定的对象是否相互相等。 |
| [explicit operator](../../aspose.email.mapi/pidtagpropertydescriptor/op_explicit/) | 将标签值转换为带标签的属性 |
| [operator !=](../../aspose.email.mapi/pidtagpropertydescriptor/op_inequality/) | 确定指定的对象是否相互不相等。 |

## 备注

带标签的属性的 ID 范围为 `0x0001` 到 `0x7FFF`；`0x8000` 以上的 ID 分配给已命名属性，这些属性由 [`PidLidPropertyDescriptor`](../pidlidpropertydescriptor/) 和 [`PidNamePropertyDescriptor`](../pidnamepropertydescriptor/) 描述。已知属性的描述符定义在 [`KnownPropertyList`](../knownpropertylist/) 中。

### 另请参见

* class [PropertyDescriptor](../propertydescriptor/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


