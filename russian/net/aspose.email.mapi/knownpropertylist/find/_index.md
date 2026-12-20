---
title: "KnownPropertyList.Find"
second_title: "Aspose.Email для .NET справка по API"
description: "KnownPropertyList метод. Находит свойства в списке согласно его PropertySet"
type: docs
weight: 100
url: /ru/net/aspose.email.mapi/knownpropertylist/find/
---
## Find(params Guid[]) {#find_8}

Находит свойства в списке в соответствии с его PropertySet.

```csharp
public PropertyDescriptor[] Find(params Guid[] propertySets)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| propertySets | Guid[] | PropertySet для поиска |

### Возвращаемое значение

Массив объектов [`PropertyDescriptor`](../../propertydescriptor/) с требуемым PropertySet, если найден в списке; иначе пустой массив.

### См. также

* class [PropertyDescriptor](../../propertydescriptor/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(string) {#find_7}

Находит свойство в списке с указанным именем.

```csharp
public PropertyDescriptor Find(string name)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | String | Имя, используемое для ссылки на свойство. |

### Возвращаемое значение

[`PropertyDescriptor`](../../propertydescriptor/) object if found in the list; otherwise null.

### См. также

* class [PropertyDescriptor](../../propertydescriptor/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(int, PropertyDataType) {#find_4}

Находит свойство [`PidTagPropertyDescriptor`](../../pidtagpropertydescriptor/) в списке

```csharp
public PidTagPropertyDescriptor Find(int id, PropertyDataType type)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | Int32 | id для поиска |
| type | PropertyDataType | Тип данных свойства |

### Возвращаемое значение

[`PidTagPropertyDescriptor`](../../pidtagpropertydescriptor/) object with defined tag if found in the list; otherwise null.

### См. также

* class [PidTagPropertyDescriptor](../../pidtagpropertydescriptor/)
* enum [PropertyDataType](../../propertydatatype/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(int) {#find_6}

Находит свойства [`PidTagPropertyDescriptor`](../../pidtagpropertydescriptor/) в списке

```csharp
public PidTagPropertyDescriptor[] Find(int id)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | Int32 | id для поиска |

### Возвращаемое значение

[`PidTagPropertyDescriptor`](../../pidtagpropertydescriptor/) Array of objects with defined tag if found in the list; otherwise empty array.

### См. также

* class [PidTagPropertyDescriptor](../../pidtagpropertydescriptor/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(long) {#find_5}

Находит свойство [`PidTagPropertyDescriptor`](../../pidtagpropertydescriptor/) в списке

```csharp
public PidTagPropertyDescriptor Find(long tag)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| тег | Int64 | Тег для поиска |

### Возвращаемое значение

[`PidTagPropertyDescriptor`](../../pidtagpropertydescriptor/) object with defined tag if found in the list; otherwise null.

### См. также

* class [PidTagPropertyDescriptor](../../pidtagpropertydescriptor/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(string, PropertyDataType, Guid) {#find_2}

Находит свойство [`PidNamePropertyDescriptor`](../../pidnamepropertydescriptor/) в списке согласно требуемым параметрам

```csharp
public PidNamePropertyDescriptor Find(string name, PropertyDataType type, Guid propertySet)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | String | Имя свойства |
| type | PropertyDataType | Тип данных свойства |
| propertySet | Guid | PropertySet свойства |

### Возвращаемое значение

[`PidNamePropertyDescriptor`](../../pidnamepropertydescriptor/) object if found in the list; otherwise null.

### См. также

* class [PidNamePropertyDescriptor](../../pidnamepropertydescriptor/)
* enum [PropertyDataType](../../propertydatatype/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(string, Guid) {#find_3}

Находит свойство [`PidNamePropertyDescriptor`](../../pidnamepropertydescriptor/) в списке согласно требуемым параметрам. Это упрощённая операция поиска без сравнения типов данных.

```csharp
public PidNamePropertyDescriptor Find(string name, Guid propertySet)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | String | Имя свойства |
| propertySet | Guid | PropertySet свойства |

### Возвращаемое значение

[`PidNamePropertyDescriptor`](../../pidnamepropertydescriptor/) object if found in the list; otherwise null.

### См. также

* class [PidNamePropertyDescriptor](../../pidnamepropertydescriptor/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(long, PropertyDataType, Guid) {#find}

Находит свойство [`PidLidPropertyDescriptor`](../../pidlidpropertydescriptor/) в списке согласно требуемым параметрам

```csharp
public PidLidPropertyDescriptor Find(long lid, PropertyDataType type, Guid propertySet)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| lid | Int64 | Длинный id свойства |
| type | PropertyDataType | Тип данных свойства |
| propertySet | Guid | PropertySet свойства |

### Возвращаемое значение

[`PidLidPropertyDescriptor`](../../pidlidpropertydescriptor/) object if found in the list; otherwise null.

### См. также

* class [PidLidPropertyDescriptor](../../pidlidpropertydescriptor/)
* enum [PropertyDataType](../../propertydatatype/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)

---

## Find(long, Guid) {#find_1}

Находит свойство [`PidLidPropertyDescriptor`](../../pidlidpropertydescriptor/) в списке согласно требуемым параметрам. Это упрощённая операция поиска без сравнения типов данных.

```csharp
public PidLidPropertyDescriptor Find(long lid, Guid propertySet)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| lid | Int64 | Длинный id свойства |
| propertySet | Guid | PropertySet свойства |

### Возвращаемое значение

[`PidLidPropertyDescriptor`](../../pidlidpropertydescriptor/) object if found in the list; otherwise null.

### См. также

* class [PidLidPropertyDescriptor](../../pidlidpropertydescriptor/)
* class [KnownPropertyList](../)
* namespace [Aspose.Email.Mapi](../../knownpropertylist/)
* assembly [Aspose.Email](../../../)


