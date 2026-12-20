---
title: "MapiNamedProperty.MapiNamedProperty"
second_title: "Aspose.Email для .NET справка по API"
description: "Конструктор MapiNamedProperty. Инициализирует новый экземпляр класса MapiNamedProperty."
type: docs
weight: 10
url: /ru/net/aspose.email.mapi/mapinamedproperty/mapinamedproperty/
---
## MapiNamedProperty() {#constructor}

Инициализирует новый экземпляр класса [`MapiNamedProperty`](../).

```csharp
public MapiNamedProperty()
```

### См. также

* class [MapiNamedProperty](../)
* namespace [Aspose.Email.Mapi](../../mapinamedproperty/)
* assembly [Aspose.Email](../../../)

---

## MapiNamedProperty(long, string, Guid, byte[]) {#constructor_4}

Инициализирует новый экземпляр класса [`MapiNamedProperty`](../) для свойства, идентифицированного строковым именем.

```csharp
public MapiNamedProperty(long propertyTag, string nameIdentifier, Guid propertyGuid, 
    byte[] propertyValue)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| propertyTag | Int64 | Тег, под которым хранится свойство: идентификатор свойства в старших 16 битах и тип данных в младших 16 битах. |
| nameIdentifier | String | Имя свойства. |
| propertyGuid | Guid | GUID набора свойств. |
| propertyValue | Byte[] | Значение в виде байтов. |

### См. также

* class [MapiNamedProperty](../)
* namespace [Aspose.Email.Mapi](../../mapinamedproperty/)
* assembly [Aspose.Email](../../../)

---

## MapiNamedProperty(long, long, Guid, byte[]) {#constructor_3}

Инициализирует новый экземпляр класса [`MapiNamedProperty`](../) для свойства, идентифицированного числовым идентификатором.

```csharp
public MapiNamedProperty(long propertyTag, long nameIdentifier, Guid propertyGuid, 
    byte[] propertyValue)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| propertyTag | Int64 | Тег, под которым хранится свойство: идентификатор свойства в старших 16 битах и тип данных в младших 16 битах. |
| nameIdentifier | Int64 | Числовой идентификатор (LID) свойства. |
| propertyGuid | Guid | GUID набора свойств. |
| propertyValue | Byte[] | Значение в виде байтов. |

### См. также

* class [MapiNamedProperty](../)
* namespace [Aspose.Email.Mapi](../../mapinamedproperty/)
* assembly [Aspose.Email](../../../)

---

## MapiNamedProperty(INamedPropertyTagProvider, PidLidPropertyDescriptor, object) {#constructor_1}

Инициализирует новый экземпляр класса [`MapiNamedProperty`](../) из дескриптора свойства с числовым идентификатором.

```csharp
public MapiNamedProperty(INamedPropertyTagProvider tagProvider, PidLidPropertyDescriptor pd, 
    object data)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| tagProvider | INamedPropertyTagProvider | Коллекция свойств, назначающая тег, например свойства сообщения. |
| pd | PidLidPropertyDescriptor | Дескриптор свойства. |
| данные | Object | Значение. |

### См. также

* interface [INamedPropertyTagProvider](../../inamedpropertytagprovider/)
* class [PidLidPropertyDescriptor](../../pidlidpropertydescriptor/)
* class [MapiNamedProperty](../)
* namespace [Aspose.Email.Mapi](../../mapinamedproperty/)
* assembly [Aspose.Email](../../../)

---

## MapiNamedProperty(INamedPropertyTagProvider, PidNamePropertyDescriptor, object) {#constructor_2}

Инициализирует новый экземпляр класса [`MapiNamedProperty`](../) из дескриптора свойства со строковым именем.

```csharp
public MapiNamedProperty(INamedPropertyTagProvider tagProvider, PidNamePropertyDescriptor pd, 
    object data)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| tagProvider | INamedPropertyTagProvider | Коллекция свойств, назначающая тег, например свойства сообщения. |
| pd | PidNamePropertyDescriptor | Дескриптор свойства. |
| данные | Object | Значение. |

### См. также

* interface [INamedPropertyTagProvider](../../inamedpropertytagprovider/)
* class [PidNamePropertyDescriptor](../../pidnamepropertydescriptor/)
* class [MapiNamedProperty](../)
* namespace [Aspose.Email.Mapi](../../mapinamedproperty/)
* assembly [Aspose.Email](../../../)


