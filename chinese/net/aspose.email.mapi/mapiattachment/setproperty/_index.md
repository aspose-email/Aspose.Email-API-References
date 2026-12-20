---
title: "MapiAttachment.SetProperty"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiAttachment 方法。将属性添加到附件或用具有相同标签的属性替换该属性"
type: docs
weight: 240
url: /zh/net/aspose.email.mapi/mapiattachment/setproperty/
---
## SetProperty(MapiProperty) {#setproperty}

向附件添加属性，或用相同标签的属性替换该属性。

```csharp
public override void SetProperty(MapiProperty value)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | MapiProperty | 要设置的属性。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *value* 为 `null`。 |
| ArgumentException | 属性的数据为 `null`。 |
| InvalidOperationException | 属性的数据类型不受支持。 |

### 另请参见

* class [MapiProperty](../../mapiproperty/)
* class [MapiAttachment](../)
* namespace [Aspose.Email.Mapi](../../mapiattachment/)
* assembly [Aspose.Email](../../../)

---

## SetProperty(PropertyDescriptor, object) {#setproperty_1}

设置附件的 MAPI 属性的值。

```csharp
public override void SetProperty(PropertyDescriptor pd, object value)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| pd | PropertyDescriptor | 属性的描述符，例如来自 [`KnownPropertyList`](../../knownpropertylist/) 的一个。 |
| value | Object | 该值为与属性数据类型匹配的 .NET 类型。 |

### 另请参见

* class [PropertyDescriptor](../../propertydescriptor/)
* class [MapiAttachment](../)
* namespace [Aspose.Email.Mapi](../../mapiattachment/)
* assembly [Aspose.Email](../../../)


