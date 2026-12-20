---
title: "PropertyDescriptor.GetInstance"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PropertyDescriptor 方法。根据其 ID 和数据类型获取已标记属性的描述符"
type: docs
weight: 80
url: /zh/net/aspose.email.mapi/propertydescriptor/getinstance/
---
## GetInstance(int, PropertyDataType) {#getinstance_2}

通过 ID 和数据类型获取已标记属性的描述符。

```csharp
public static PidTagPropertyDescriptor GetInstance(int id, PropertyDataType dataType)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | Int32 | 属性的 16 位 ID。 |
| dataType | PropertyDataType | 属性的数据类型。 |

### 返回值

描述符：如果属性已知，则来自[`KnownPropertyList`](../../knownpropertylist/)的那个；否则为新创建的。

### 另请参见

* class [PidTagPropertyDescriptor](../../pidtagpropertydescriptor/)
* enum [PropertyDataType](../../propertydatatype/)
* class [PropertyDescriptor](../)
* namespace [Aspose.Email.Mapi](../../propertydescriptor/)
* assembly [Aspose.Email](../../../)

---

## GetInstance(long) {#getinstance_3}

通过标签获取已标记属性的描述符。

```csharp
public static PidTagPropertyDescriptor GetInstance(long tag)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | Int64 | 属性的标签。 |

### 返回值

描述符：如果属性已知，则来自[`KnownPropertyList`](../../knownpropertylist/)的那个；否则为新创建的。

### 另请参见

* class [PidTagPropertyDescriptor](../../pidtagpropertydescriptor/)
* class [PropertyDescriptor](../)
* namespace [Aspose.Email.Mapi](../../propertydescriptor/)
* assembly [Aspose.Email](../../../)

---

## GetInstance(long, PropertyDataType, Guid) {#getinstance}

通过数值 ID（LID）获取已命名属性的描述符。

```csharp
public static PidLidPropertyDescriptor GetInstance(long lid, PropertyDataType dataType, 
    Guid propertySet)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| lid | Int64 | 属性的数值 ID。 |
| dataType | PropertyDataType | 属性的数据类型。 |
| propertySet | Guid | 属性集的 GUID。 |

### 返回值

描述符：如果属性已知，则来自[`KnownPropertyList`](../../knownpropertylist/)的那个；否则为新创建的。

### 另请参见

* class [PidLidPropertyDescriptor](../../pidlidpropertydescriptor/)
* enum [PropertyDataType](../../propertydatatype/)
* class [PropertyDescriptor](../)
* namespace [Aspose.Email.Mapi](../../propertydescriptor/)
* assembly [Aspose.Email](../../../)

---

## GetInstance(string, PropertyDataType, Guid) {#getinstance_1}

通过名称获取已命名属性的描述符。

```csharp
public static PidNamePropertyDescriptor GetInstance(string name, PropertyDataType dataType, 
    Guid propertySet)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | 字符串 | 属性的名称。 |
| dataType | PropertyDataType | 属性的数据类型。 |
| propertySet | Guid | 属性集的 GUID。 |

### 返回值

描述符：如果属性已知，则来自[`KnownPropertyList`](../../knownpropertylist/)的那个；否则为新创建的。

### 另请参见

* class [PidNamePropertyDescriptor](../../pidnamepropertydescriptor/)
* enum [PropertyDataType](../../propertydatatype/)
* class [PropertyDescriptor](../)
* namespace [Aspose.Email.Mapi](../../propertydescriptor/)
* assembly [Aspose.Email](../../../)

---

## GetInstance(MapiProperty) {#getinstance_4}

获取 MAPI 属性的描述符。

```csharp
public static PropertyDescriptor GetInstance(MapiProperty property)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 属性 | MapiProperty | 属性。 |

### 返回值

*property* 的描述符。

### 另请参见

* class [MapiProperty](../../mapiproperty/)
* class [PropertyDescriptor](../)
* namespace [Aspose.Email.Mapi](../../propertydescriptor/)
* assembly [Aspose.Email](../../../)


