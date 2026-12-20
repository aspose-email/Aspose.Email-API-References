---
title: "类 MessageObjectProperty"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.Msg.MessageObjectProperty 类。表示 MessageObject 上的属性"
type: docs
weight: 17840
url: /zh/net/aspose.email.mapi.msg/messageobjectproperty/
---
## MessageObjectProperty class

表示在 [`MessageObject`](../messageobject/) 上的属性。

```csharp
public sealed class MessageObjectProperty
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MessageObjectProperty](messageobjectproperty/#constructor_1)(long, MapiPropertyFlags, object) | 初始化 `MessageObjectProperty` 类的新实例。 |
| [MessageObjectProperty](messageobjectproperty/#constructor)(int, MapiType, MapiPropertyFlags, object) | 初始化 `MessageObjectProperty` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Atomic](../../aspose.email.mapi.msg/messageobjectproperty/atomic/) { get; } | 获取一个值，指示此 `MessageObjectProperty` 是否为原子。 |
| [Flags](../../aspose.email.mapi.msg/messageobjectproperty/flags/) { get; } | 获取属性上设置的标志。 |
| [Guid](../../aspose.email.mapi.msg/messageobjectproperty/guid/) { get; set; } | 获取或设置已命名属性的 GUID。 |
| [Id](../../aspose.email.mapi.msg/messageobjectproperty/id/) { get; } | 获取属性的 id。 |
| [Name](../../aspose.email.mapi.msg/messageobjectproperty/name/) { get; set; } | 获取或设置属性的名称（如果已命名）。 |
| [Named](../../aspose.email.mapi.msg/messageobjectproperty/named/) { get; } | 获取一个值，指示此 `MessageObjectProperty` 是否为已命名属性。 |
| [NameId](../../aspose.email.mapi.msg/messageobjectproperty/nameid/) { get; set; } | 获取或设置属性的名称 id（如果已命名）。 |
| [PropertyKind](../../aspose.email.mapi.msg/messageobjectproperty/propertykind/) { get; set; } | 获取或设置属性的类型（如果已命名）。 |
| [PropertyTag](../../aspose.email.mapi.msg/messageobjectproperty/propertytag/) { get; } | 获取属性标签，这是一个包含 [`Id`](./id/) 和 [`PropertyType`](./propertytype/) 的组合值 |
| [PropertyType](../../aspose.email.mapi.msg/messageobjectproperty/propertytype/) { get; } | 获取属性的类型。 |
| [Value](../../aspose.email.mapi.msg/messageobjectproperty/value/) { get; set; } | 获取或设置属性的值。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [ToDateTime](../../aspose.email.mapi.msg/messageobjectproperty/todatetime/)() | 将属性的值转换为 DateTime。 |
| [ToGuid](../../aspose.email.mapi.msg/messageobjectproperty/toguid/)() | 将属性的值转换为 [`Guid`](./guid/)。 |
| [ToInt](../../aspose.email.mapi.msg/messageobjectproperty/toint/)() | 将属性的值转换为整数。 |
| [ToList&lt;T&gt;](../../aspose.email.mapi.msg/messageobjectproperty/tolist/)() | 将属性的值转换为值列表。 |
| [ToStringRepresentation](../../aspose.email.mapi.msg/messageobjectproperty/tostringrepresentation/)() | 将属性的值转换为字符串。 |

### 另请参见

* namespace [Aspose.Email.Mapi.Msg](../../aspose.email.mapi.msg/)
* assembly [Aspose.Email](../../)


