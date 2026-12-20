---
title: "类 PidNamePropertyDescriptor"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.PidNamePropertyDescriptor 类。描述在属性集中由字符串名称标识的命名属性"
type: docs
weight: 17950
url: /zh/net/aspose.email.mapi/pidnamepropertydescriptor/
---
## PidNamePropertyDescriptor class

描述在属性集内由字符串名称标识的命名属性。

```csharp
public class PidNamePropertyDescriptor : PropertyDescriptor
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [PidNamePropertyDescriptor](pidnamepropertydescriptor/#constructor)(string, PropertyDataType, Guid) | 初始化 `PidNamePropertyDescriptor` 类的新实例。 |
| [PidNamePropertyDescriptor](pidnamepropertydescriptor/#constructor_1)(string, string, PropertyDataType, Guid) | 初始化 `PidNamePropertyDescriptor` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [CanonicalName](../../aspose.email.mapi/propertydescriptor/canonicalname/) { get; } | 获取属性的规范名称，如 [MS-OXPROPS] 所示。前缀指示属性的标识方式：`PidLid` 通过属性集内的数值 ID，`PidName` 通过属性集内的字符串名称，`PidTag` 通过固定的 16 位 ID。 |
| [DataType](../../aspose.email.mapi/propertydescriptor/datatype/) { get; } | 获取属性值的数据类型。 |
| [MultipleValuesDataType](../../aspose.email.mapi/propertydescriptor/multiplevaluesdatatype/) { get; } | 获取指示属性是否为多值的值。 |
| [Name](../../aspose.email.mapi/propertydescriptor/name/) { get; } | 获取属性的别名，例如 `PR_SUBJECT`，或已命名属性的名称。 |
| [PropertySet](../../aspose.email.mapi/pidnamepropertydescriptor/propertyset/) { get; } | 获取属性所属属性集的 GUID。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [Equals](../../aspose.email.mapi/pidnamepropertydescriptor/equals/#equals_1)(object) | 确定指定的对象是否等于此描述符。 |
| override [Equals](../../aspose.email.mapi/pidnamepropertydescriptor/equals/#equals)(PropertyDescriptor) | 确定指定的描述符是否描述相同的属性。 |
| override [GetHashCode](../../aspose.email.mapi/pidnamepropertydescriptor/gethashcode/)() | 返回描述符的哈希码。 |
| override [ToString](../../aspose.email.mapi/pidnamepropertydescriptor/tostring/)() | 返回描述属性的字符串，采用 [`Parse`](../propertydescriptor/parse/) 可接受的形式。 |
| [operator ==](../../aspose.email.mapi/pidnamepropertydescriptor/op_equality/) | 确定指定的对象是否相互相等。 |
| [operator !=](../../aspose.email.mapi/pidnamepropertydescriptor/op_inequality/) | 确定指定的对象是否相互不相等。 |

## 备注

命名属性没有固定的标签：它通过属性集的 GUID（例如 `PS_PUBLIC_STRINGS`）以及名称来标识。自定义属性通常属于此类。将描述符传递给 [`SetProperty`](../mapipropertycontainer/setproperty/) 或 [`GetProperty`](../mapipropertycontainer/getproperty/)，标签会为您解析；请参阅 [`MapiPropertyContainer`](../mapipropertycontainer/) 的示例。已知属性的描述符在 [`KnownPropertyList`](../knownpropertylist/) 中定义。

### 另请参见

* class [PropertyDescriptor](../propertydescriptor/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


