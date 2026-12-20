---
title: "MapiNamedProperty.MapiNamedProperty"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiNamedProperty 构造函数。初始化一个 MapiNamedProperty 类的新实例"
type: docs
weight: 10
url: /zh/net/aspose.email.mapi/mapinamedproperty/mapinamedproperty/
---
## MapiNamedProperty() {#constructor}

初始化一个 [`MapiNamedProperty`](../) 类的新实例。

```csharp
public MapiNamedProperty()
```

### 另请参见

* class [MapiNamedProperty](../)
* namespace [Aspose.Email.Mapi](../../mapinamedproperty/)
* assembly [Aspose.Email](../../../)

---

## MapiNamedProperty(long, string, Guid, byte[]) {#constructor_4}

初始化一个针对通过字符串名称标识的属性的 [`MapiNamedProperty`](../) 类的新实例。

```csharp
public MapiNamedProperty(long propertyTag, string nameIdentifier, Guid propertyGuid, 
    byte[] propertyValue)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| propertyTag | Int64 | 属性存储的标签：属性 ID 位于高位 16 位，数据类型位于低位 16 位。 |
| nameIdentifier | 字符串 | 属性的名称。 |
| propertyGuid | Guid | 属性集的 GUID。 |
| propertyValue | Byte[] | 该值，以字节形式。 |

### 另请参见

* class [MapiNamedProperty](../)
* namespace [Aspose.Email.Mapi](../../mapinamedproperty/)
* assembly [Aspose.Email](../../../)

---

## MapiNamedProperty(long, long, Guid, byte[]) {#constructor_3}

初始化一个针对通过数值 ID 标识的属性的 [`MapiNamedProperty`](../) 类的新实例。

```csharp
public MapiNamedProperty(long propertyTag, long nameIdentifier, Guid propertyGuid, 
    byte[] propertyValue)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| propertyTag | Int64 | 属性存储的标签：属性 ID 位于高位 16 位，数据类型位于低位 16 位。 |
| nameIdentifier | Int64 | 属性的数值 ID (LID)。 |
| propertyGuid | Guid | 属性集的 GUID。 |
| propertyValue | Byte[] | 该值，以字节形式。 |

### 另请参见

* class [MapiNamedProperty](../)
* namespace [Aspose.Email.Mapi](../../mapinamedproperty/)
* assembly [Aspose.Email](../../../)

---

## MapiNamedProperty(INamedPropertyTagProvider, PidLidPropertyDescriptor, object) {#constructor_1}

从具有数值 ID 的属性描述符初始化一个 [`MapiNamedProperty`](../) 类的新实例。

```csharp
public MapiNamedProperty(INamedPropertyTagProvider tagProvider, PidLidPropertyDescriptor pd, 
    object data)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tagProvider | INamedPropertyTagProvider | 分配标签的属性集合，例如消息的属性。 |
| pd | PidLidPropertyDescriptor | 属性的描述符。 |
| 数据 | Object | 该值。 |

### 另请参见

* interface [INamedPropertyTagProvider](../../inamedpropertytagprovider/)
* class [PidLidPropertyDescriptor](../../pidlidpropertydescriptor/)
* class [MapiNamedProperty](../)
* namespace [Aspose.Email.Mapi](../../mapinamedproperty/)
* assembly [Aspose.Email](../../../)

---

## MapiNamedProperty(INamedPropertyTagProvider, PidNamePropertyDescriptor, object) {#constructor_2}

从具有字符串名称的属性描述符初始化一个新的 [`MapiNamedProperty`](../) 类实例。

```csharp
public MapiNamedProperty(INamedPropertyTagProvider tagProvider, PidNamePropertyDescriptor pd, 
    object data)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tagProvider | INamedPropertyTagProvider | 分配标签的属性集合，例如消息的属性。 |
| pd | PidNamePropertyDescriptor | 属性的描述符。 |
| 数据 | Object | 该值。 |

### 另请参见

* interface [INamedPropertyTagProvider](../../inamedpropertytagprovider/)
* class [PidNamePropertyDescriptor](../../pidnamepropertydescriptor/)
* class [MapiNamedProperty](../)
* namespace [Aspose.Email.Mapi](../../mapinamedproperty/)
* assembly [Aspose.Email](../../../)


