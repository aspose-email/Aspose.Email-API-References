---
title: "PropertyDescriptor.GetInstance"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PropertyDescriptor. Получает дескриптор помеченного свойства по его идентификатору и типу данных"
type: docs
weight: 80
url: /ru/net/aspose.email.mapi/propertydescriptor/getinstance/
---
## GetInstance(int, PropertyDataType) {#getinstance_2}

Получает дескриптор помеченного свойства по его идентификатору и типу данных.

```csharp
public static PidTagPropertyDescriptor GetInstance(int id, PropertyDataType dataType)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | Int32 | 16‑битный идентификатор свойства. |
| dataType | PropertyDataType | Тип данных свойства. |

### Возвращаемое значение

Дескриптор: тот, который берётся из [`KnownPropertyList`](../../knownpropertylist/), если свойство известно; иначе новый.

### См. также

* class [PidTagPropertyDescriptor](../../pidtagpropertydescriptor/)
* enum [PropertyDataType](../../propertydatatype/)
* class [PropertyDescriptor](../)
* namespace [Aspose.Email.Mapi](../../propertydescriptor/)
* assembly [Aspose.Email](../../../)

---

## GetInstance(long) {#getinstance_3}

Получает дескриптор помеченного свойства по его тегу.

```csharp
public static PidTagPropertyDescriptor GetInstance(long tag)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| тег | Int64 | Тег свойства. |

### Возвращаемое значение

Дескриптор: тот, который берётся из [`KnownPropertyList`](../../knownpropertylist/), если свойство известно; иначе новый.

### См. также

* class [PidTagPropertyDescriptor](../../pidtagpropertydescriptor/)
* class [PropertyDescriptor](../)
* namespace [Aspose.Email.Mapi](../../propertydescriptor/)
* assembly [Aspose.Email](../../../)

---

## GetInstance(long, PropertyDataType, Guid) {#getinstance}

Получает дескриптор именованного свойства по его числовому идентификатору (LID).

```csharp
public static PidLidPropertyDescriptor GetInstance(long lid, PropertyDataType dataType, 
    Guid propertySet)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| lid | Int64 | Числовой идентификатор свойства. |
| dataType | PropertyDataType | Тип данных свойства. |
| propertySet | Guid | GUID набора свойств. |

### Возвращаемое значение

Дескриптор: тот, который берётся из [`KnownPropertyList`](../../knownpropertylist/), если свойство известно; иначе новый.

### См. также

* class [PidLidPropertyDescriptor](../../pidlidpropertydescriptor/)
* enum [PropertyDataType](../../propertydatatype/)
* class [PropertyDescriptor](../)
* namespace [Aspose.Email.Mapi](../../propertydescriptor/)
* assembly [Aspose.Email](../../../)

---

## GetInstance(string, PropertyDataType, Guid) {#getinstance_1}

Получает дескриптор именованного свойства по его имени.

```csharp
public static PidNamePropertyDescriptor GetInstance(string name, PropertyDataType dataType, 
    Guid propertySet)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | String | Имя свойства. |
| dataType | PropertyDataType | Тип данных свойства. |
| propertySet | Guid | GUID набора свойств. |

### Возвращаемое значение

Дескриптор: тот, который берётся из [`KnownPropertyList`](../../knownpropertylist/), если свойство известно; иначе новый.

### См. также

* class [PidNamePropertyDescriptor](../../pidnamepropertydescriptor/)
* enum [PropertyDataType](../../propertydatatype/)
* class [PropertyDescriptor](../)
* namespace [Aspose.Email.Mapi](../../propertydescriptor/)
* assembly [Aspose.Email](../../../)

---

## GetInstance(MapiProperty) {#getinstance_4}

Получает дескриптор свойства MAPI.

```csharp
public static PropertyDescriptor GetInstance(MapiProperty property)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| свойство | MapiProperty | Свойство. |

### Возвращаемое значение

Дескриптор *property*.

### См. также

* class [MapiProperty](../../mapiproperty/)
* class [PropertyDescriptor](../)
* namespace [Aspose.Email.Mapi](../../propertydescriptor/)
* assembly [Aspose.Email](../../../)


