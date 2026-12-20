---
title: "KnownPropertyList.Find"
second_title: "Aspose.Email 的 .NET API 参考"
description: "KnownPropertyList 方法。根据其 PropertySet 在列表中查找属性"
type: docs
weight: 100
url: /zh/net/aspose.email.mapi/knownpropertylist/find/
---
## Find(params Guid[]) {#find_8}

根据其 PropertySet 在列表中查找属性。

```csharp
public PropertyDescriptor[] Find(params Guid[] propertySets)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 属性集 | Guid[] | 要查找的 PropertySet |

### 返回值

数组，包含具有所需 PropertySet 的 [`PropertyDescriptor`](../../propertydescriptor/) 对象（如果在列表中找到）；否则为空数组。

### 另请参见

* class [PropertyDescriptor](../../propertydescriptor/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(string) {#find_7}

在列表中查找具有指定名称的属性。

```csharp
public PropertyDescriptor Find(string name)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | 字符串 | 用于引用该属性的名称。 |

### 返回值

[`PropertyDescriptor`](../../propertydescriptor/) object if found in the list; otherwise null.

### 另请参见

* class [PropertyDescriptor](../../propertydescriptor/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(int, PropertyDataType) {#find_4}

在列表中查找 [`PidTagPropertyDescriptor`](../../pidtagpropertydescriptor/) 属性

```csharp
public PidTagPropertyDescriptor Find(int id, PropertyDataType type)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | Int32 | 要查找的 id |
| type | PropertyDataType | 属性的数据类型 |

### 返回值

[`PidTagPropertyDescriptor`](../../pidtagpropertydescriptor/) object with defined tag if found in the list; otherwise null.

### 另请参见

* class [PidTagPropertyDescriptor](../../pidtagpropertydescriptor/)
* enum [PropertyDataType](../../propertydatatype/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(int) {#find_6}

在列表中查找 [`PidTagPropertyDescriptor`](../../pidtagpropertydescriptor/) 属性

```csharp
public PidTagPropertyDescriptor[] Find(int id)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | Int32 | 要查找的 id |

### 返回值

[`PidTagPropertyDescriptor`](../../pidtagpropertydescriptor/) Array of objects with defined tag if found in the list; otherwise empty array.

### 另请参见

* class [PidTagPropertyDescriptor](../../pidtagpropertydescriptor/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(long) {#find_5}

在列表中查找 [`PidTagPropertyDescriptor`](../../pidtagpropertydescriptor/) 属性

```csharp
public PidTagPropertyDescriptor Find(long tag)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | Int64 | 要查找的标签 |

### 返回值

[`PidTagPropertyDescriptor`](../../pidtagpropertydescriptor/) object with defined tag if found in the list; otherwise null.

### 另请参见

* class [PidTagPropertyDescriptor](../../pidtagpropertydescriptor/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(string, PropertyDataType, Guid) {#find_2}

根据所需参数在列表中查找 [`PidNamePropertyDescriptor`](../../pidnamepropertydescriptor/) 属性

```csharp
public PidNamePropertyDescriptor Find(string name, PropertyDataType type, Guid propertySet)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | 字符串 | 属性的名称 |
| type | PropertyDataType | 属性的数据类型 |
| propertySet | Guid | 属性的 PropertySet |

### 返回值

[`PidNamePropertyDescriptor`](../../pidnamepropertydescriptor/) object if found in the list; otherwise null.

### 另请参见

* class [PidNamePropertyDescriptor](../../pidnamepropertydescriptor/)
* enum [PropertyDataType](../../propertydatatype/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(string, Guid) {#find_3}

根据所需参数在列表中查找 [`PidNamePropertyDescriptor`](../../pidnamepropertydescriptor/) 属性。这是简化的搜索操作，不进行数据类型比较。

```csharp
public PidNamePropertyDescriptor Find(string name, Guid propertySet)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | 字符串 | 属性的名称 |
| propertySet | Guid | 属性的 PropertySet |

### 返回值

[`PidNamePropertyDescriptor`](../../pidnamepropertydescriptor/) object if found in the list; otherwise null.

### 另请参见

* class [PidNamePropertyDescriptor](../../pidnamepropertydescriptor/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(long, PropertyDataType, Guid) {#find}

根据所需参数在列表中查找 [`PidLidPropertyDescriptor`](../../pidlidpropertydescriptor/) 属性

```csharp
public PidLidPropertyDescriptor Find(long lid, PropertyDataType type, Guid propertySet)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| lid | Int64 | 属性的长 id |
| type | PropertyDataType | 属性的数据类型 |
| propertySet | Guid | 属性的 PropertySet |

### 返回值

[`PidLidPropertyDescriptor`](../../pidlidpropertydescriptor/) object if found in the list; otherwise null.

### 另请参见

* class [PidLidPropertyDescriptor](../../pidlidpropertydescriptor/)
* enum [PropertyDataType](../../propertydatatype/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(long, Guid) {#find_1}

根据所需参数在列表中查找 [`PidLidPropertyDescriptor`](../../pidlidpropertydescriptor/) 属性。这是简化的搜索操作，不进行数据类型比较。

```csharp
public PidLidPropertyDescriptor Find(long lid, Guid propertySet)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| lid | Int64 | 属性的长 id |
| propertySet | Guid | 属性的 PropertySet |

### 返回值

[`PidLidPropertyDescriptor`](../../pidlidpropertydescriptor/) object if found in the list; otherwise null.

### 另请参见

* class [PidLidPropertyDescriptor](../../pidlidpropertydescriptor/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)


