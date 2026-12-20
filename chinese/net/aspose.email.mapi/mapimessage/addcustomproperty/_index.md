---
title: "MapiMessage.AddCustomProperty"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiMessage 方法。添加具有字符串名称的自定义命名属性。"
type: docs
weight: 330
url: /zh/net/aspose.email.mapi/mapimessage/addcustomproperty/
---
## AddCustomProperty(MapiProperty, string) {#addcustomproperty}

添加具有字符串名称的自定义命名属性。

```csharp
public void AddCustomProperty(MapiProperty property, string stringNameId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 属性 | MapiProperty | 该属性及其类型和值。 |
| stringNameId | 字符串 | 属性的名称。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *property* 为 `null`。 |
| ArgumentException | 属性的数据为 `null`。 |
| NotSupportedException | 属性的数据类型不受支持。 |

### 另请参见

* class [MapiProperty](../../mapiproperty/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## AddCustomProperty(MapiPropertyType, byte[], string) {#addcustomproperty_1}

添加具有字符串名称的自定义命名属性。

```csharp
public void AddCustomProperty(MapiPropertyType type, byte[] data, string stringNameId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| type | MapiPropertyType | 属性的数据类型。 |
| 数据 | Byte[] | 属性的值，以字节形式表示。 |
| stringNameId | 字符串 | 属性的名称。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *data* 为 `null`。 |
| NotSupportedException | *type* 不受支持。 |

### 另请参见

* enum [MapiPropertyType](../../mapipropertytype/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


