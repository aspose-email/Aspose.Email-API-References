---
title: "Класс PidNamePropertyDescriptor"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.PidNamePropertyDescriptor. Описывает именованное свойство, идентифицируемое строковым именем внутри набора свойств"
type: docs
weight: 17950
url: /ru/net/aspose.email.mapi/pidnamepropertydescriptor/
---
## PidNamePropertyDescriptor class

Описывает именованное свойство, идентифицируемое строковым именем в наборе свойств.

```csharp
public class PidNamePropertyDescriptor : PropertyDescriptor
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [PidNamePropertyDescriptor](pidnamepropertydescriptor/#constructor)(string, PropertyDataType, Guid) | Инициализирует новый экземпляр класса `PidNamePropertyDescriptor`. |
| [PidNamePropertyDescriptor](pidnamepropertydescriptor/#constructor_1)(string, string, PropertyDataType, Guid) | Инициализирует новый экземпляр класса `PidNamePropertyDescriptor`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [CanonicalName](../../aspose.email.mapi/propertydescriptor/canonicalname/) { get; } | Получает каноническое имя свойства, как в [MS-OXPROPS]. Префикс указывает, как свойство идентифицируется: `PidLid` — по числовому идентификатору внутри набора свойств, `PidName` — по строковому имени внутри набора свойств, `PidTag` — по фиксированному 16‑битному идентификатору. |
| [DataType](../../aspose.email.mapi/propertydescriptor/datatype/) { get; } | Получает тип данных значения свойства. |
| [MultipleValuesDataType](../../aspose.email.mapi/propertydescriptor/multiplevaluesdatatype/) { get; } | Получает значение, указывающее, является ли свойство многозначным. |
| [Name](../../aspose.email.mapi/propertydescriptor/name/) { get; } | Получает альтернативное имя свойства, например `PR_SUBJECT`, или имя именованного свойства. |
| [PropertySet](../../aspose.email.mapi/pidnamepropertydescriptor/propertyset/) { get; } | Получает GUID набора свойств, к которому принадлежит свойство. |

## Методы

| Имя | Описание |
| --- | --- |
| override [Equals](../../aspose.email.mapi/pidnamepropertydescriptor/equals/#equals_1)(object) | Определяет, равен ли указанный объект этому дескриптору. |
| override [Equals](../../aspose.email.mapi/pidnamepropertydescriptor/equals/#equals)(PropertyDescriptor) | Определяет, описывает ли указанный дескриптор то же свойство. |
| override [GetHashCode](../../aspose.email.mapi/pidnamepropertydescriptor/gethashcode/)() | Возвращает хеш‑код дескриптора. |
| override [ToString](../../aspose.email.mapi/pidnamepropertydescriptor/tostring/)() | Возвращает строку, описывающую свойство, в формате, принимаемом функцией [`Parse`](../propertydescriptor/parse/). |
| [operator ==](../../aspose.email.mapi/pidnamepropertydescriptor/op_equality/) | Определяет, равны ли указанные объекты друг другу. |
| [operator !=](../../aspose.email.mapi/pidnamepropertydescriptor/op_inequality/) | Определяет, не равны ли указанные объекты друг другу. |

## Замечания

У именованного свойства нет фиксированного тега: оно идентифицируется GUID его набора свойств, например `PS_PUBLIC_STRINGS`, и его именем. Пользовательские свойства обычно имеют такой вид. Передайте дескриптор в [`SetProperty`](../mapipropertycontainer/setproperty/) или [`GetProperty`](../mapipropertycontainer/getproperty/), и тег будет определён автоматически; см. пример в [`MapiPropertyContainer`](../mapipropertycontainer/). Дескрипторы известных свойств определены в [`KnownPropertyList`](../knownpropertylist/).

### См. также

* class [PropertyDescriptor](../propertydescriptor/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


