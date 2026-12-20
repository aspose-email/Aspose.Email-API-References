---
title: "MapiPropertyContainer.SetProperty"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiPropertyContainer 方法。添加属性或用相同标签的属性替换"
type: docs
weight: 120
url: /zh/net/aspose.email.mapi/mapipropertycontainer/setproperty/
---
## SetProperty(MapiProperty) {#setproperty}

添加属性，或替换具有相同标签的属性。

```csharp
public virtual void SetProperty(MapiProperty value)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | MapiProperty | 要设置的属性。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *value* 为 null。 |
| ArgumentException | 如果属性数据为 null。 |
| InvalidOperationException | 如果数据类型不受支持。 |

### 另请参见

* class [MapiProperty](../../mapiproperty/)
* class [MapiPropertyContainer](../)
* namespace [Aspose.Email.Mapi](../../mapipropertycontainer/)
* assembly [Aspose.Email](../../../)

---

## SetProperty(PropertyDescriptor, object) {#setproperty_1}

设置 MAPI 属性的值，如有需要则创建该属性。

```csharp
public virtual void SetProperty(PropertyDescriptor pd, object value)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| pd | PropertyDescriptor | 属性的描述符，例如来自 [`KnownPropertyList`](../../knownpropertylist/) 的一个。 |
| value | Object | 该值为与属性数据类型匹配的 .NET 类型。 |

### 另请参见

* class [PropertyDescriptor](../../propertydescriptor/)
* class [MapiPropertyContainer](../)
* namespace [Aspose.Email.Mapi](../../mapipropertycontainer/)
* assembly [Aspose.Email](../../../)


