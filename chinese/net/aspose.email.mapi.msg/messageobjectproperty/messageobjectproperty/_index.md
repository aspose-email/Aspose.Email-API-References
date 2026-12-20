---
title: "MessageObjectProperty.MessageObjectProperty"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MessageObjectProperty 构造函数。初始化 MessageObjectProperty 类的新实例。"
type: docs
weight: 10
url: /zh/net/aspose.email.mapi.msg/messageobjectproperty/messageobjectproperty/
---
## MessageObjectProperty(long, MapiPropertyFlags, object) {#constructor_1}

初始化 [`MessageObjectProperty`](../) 类的新实例。

```csharp
public MessageObjectProperty(long propertyTag, MapiPropertyFlags flags, object value)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| propertyTag | Int64 | 属性标签。 |
| 标志 | MapiPropertyFlags | 要设置的标志。 |
| value | Object | 属性的值。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *value* 为 null。 |
| InvalidEnumArgumentException | 如果 *propertyTag* 包含无效的类型定义。\" |

### 另请参见

* enum [MapiPropertyFlags](../../mapipropertyflags/)
* class [MessageObjectProperty](../)
* namespace [Aspose.Email.Mapi.Msg](../../messageobjectproperty/)
* assembly [Aspose.Email](../../../)

---

## MessageObjectProperty(int, MapiType, MapiPropertyFlags, object) {#constructor}

初始化 [`MessageObjectProperty`](../) 类的新实例。

```csharp
public MessageObjectProperty(int id, MapiType type, MapiPropertyFlags flags, object value)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | Int32 | 该 id。 |
| type | MapiType | 属性的类型。 |
| 标志 | MapiPropertyFlags | 要设置的标志。 |
| value | Object | 属性的值。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *value* 为 null。 |
| InvalidEnumArgumentException | 如果 *type* 无效。\" |

### 另请参见

* enum [MapiType](../../mapitype/)
* enum [MapiPropertyFlags](../../mapipropertyflags/)
* class [MessageObjectProperty](../)
* namespace [Aspose.Email.Mapi.Msg](../../messageobjectproperty/)
* assembly [Aspose.Email](../../../)


