---
title: "Класс PidLidPropertyDescriptor"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.PidLidPropertyDescriptor. Описывает именованное свойство, идентифицированное числовым ID LID в наборе свойств."
type: docs
weight: 17940
url: /ru/net/aspose.email.mapi/pidlidpropertydescriptor/
---
## PidLidPropertyDescriptor class

Описывает именованное свойство, идентифицируемое числовым ID (LID) в наборе свойств.

```csharp
public class PidLidPropertyDescriptor : PropertyDescriptor
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [PidLidPropertyDescriptor](pidlidpropertydescriptor/#constructor)(long, PropertyDataType, Guid) | Инициализирует новый экземпляр класса `PidLidPropertyDescriptor`. |
| [PidLidPropertyDescriptor](pidlidpropertydescriptor/#constructor_1)(string, long, PropertyDataType, Guid) | Инициализирует новый экземпляр класса `PidLidPropertyDescriptor`. |
| [PidLidPropertyDescriptor](pidlidpropertydescriptor/#constructor_2)(string, string, long, PropertyDataType, Guid) | Инициализирует новый экземпляр класса `PidLidPropertyDescriptor`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [CanonicalName](../../aspose.email.mapi/propertydescriptor/canonicalname/) { get; } | Получает каноническое имя свойства, как в [MS-OXPROPS]. Префикс указывает, как свойство идентифицируется: `PidLid` — по числовому идентификатору внутри набора свойств, `PidName` — по строковому имени внутри набора свойств, `PidTag` — по фиксированному 16‑битному идентификатору. |
| [DataType](../../aspose.email.mapi/propertydescriptor/datatype/) { get; } | Получает тип данных значения свойства. |
| [LongId](../../aspose.email.mapi/pidlidpropertydescriptor/longid/) { get; } | Получает числовой идентификатор (LID) свойства в его наборе свойств. |
| [MultipleValuesDataType](../../aspose.email.mapi/propertydescriptor/multiplevaluesdatatype/) { get; } | Получает значение, указывающее, является ли свойство многозначным. |
| [Name](../../aspose.email.mapi/propertydescriptor/name/) { get; } | Получает альтернативное имя свойства, например `PR_SUBJECT`, или имя именованного свойства. |
| [PropertySet](../../aspose.email.mapi/pidlidpropertydescriptor/propertyset/) { get; } | Получает GUID набора свойств, к которому принадлежит свойство. |

## Методы

| Имя | Описание |
| --- | --- |
| override [Equals](../../aspose.email.mapi/pidlidpropertydescriptor/equals/#equals_1)(object) | Определяет, равен ли указанный объект этому дескриптору. |
| override [Equals](../../aspose.email.mapi/pidlidpropertydescriptor/equals/#equals)(PropertyDescriptor) | Определяет, описывает ли указанный дескриптор то же свойство. |
| override [GetHashCode](../../aspose.email.mapi/pidlidpropertydescriptor/gethashcode/)() | Возвращает хеш‑код дескриптора. |
| override [ToString](../../aspose.email.mapi/pidlidpropertydescriptor/tostring/)() | Возвращает строку, описывающую свойство, в формате, принимаемом функцией [`Parse`](../propertydescriptor/parse/). |
| [operator ==](../../aspose.email.mapi/pidlidpropertydescriptor/op_equality/) | Определяет, равны ли указанные объекты друг другу. |
| [operator !=](../../aspose.email.mapi/pidlidpropertydescriptor/op_inequality/) | Определяет, не равны ли указанные объекты друг другу. |

## Замечания

Именованное свойство не имеет фиксированного тега: оно идентифицируется GUID набора свойств, например `PSETID_Appointment`, и идентификатором внутри него. Передайте дескриптор в [`SetProperty`](../mapipropertycontainer/setproperty/) или [`GetProperty`](../mapipropertycontainer/getproperty/), и тег будет определён для вас. Для свойств, идентифицируемых строковым именем, используйте [`PidNamePropertyDescriptor`](../pidnamepropertydescriptor/), для помеченных свойств — [`PidTagPropertyDescriptor`](../pidtagpropertydescriptor/). Дескрипторы известных свойств определены в [`KnownPropertyList`](../knownpropertylist/).

### См. также

* class [PropertyDescriptor](../propertydescriptor/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


