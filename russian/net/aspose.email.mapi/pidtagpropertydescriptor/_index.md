---
title: "Класс PidTagPropertyDescriptor"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.PidTagPropertyDescriptor. Описывает помеченное свойство — свойство с фиксированным 16‑битным идентификатором и 16‑битным типом данных."
type: docs
weight: 17960
url: /ru/net/aspose.email.mapi/pidtagpropertydescriptor/
---
## PidTagPropertyDescriptor class

Описывает тегированное свойство: свойство с фиксированным 16-битным ID и 16-битным типом данных.

```csharp
public class PidTagPropertyDescriptor : PropertyDescriptor
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [PidTagPropertyDescriptor](pidtagpropertydescriptor/#constructor_1)(long) | Инициализирует новый экземпляр класса `PidTagPropertyDescriptor`. |
| [PidTagPropertyDescriptor](pidtagpropertydescriptor/#constructor)(int, PropertyDataType) | Инициализирует новый экземпляр класса `PidTagPropertyDescriptor`. |
| [PidTagPropertyDescriptor](pidtagpropertydescriptor/#constructor_2)(string, int, PropertyDataType) | Инициализирует новый экземпляр класса `PidTagPropertyDescriptor`. |
| [PidTagPropertyDescriptor](pidtagpropertydescriptor/#constructor_4)(string, string, long) | Инициализирует новый экземпляр класса `PidTagPropertyDescriptor`. |
| [PidTagPropertyDescriptor](pidtagpropertydescriptor/#constructor_3)(string, string, int, PropertyDataType) | Инициализирует новый экземпляр класса `PidTagPropertyDescriptor`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [CanonicalName](../../aspose.email.mapi/propertydescriptor/canonicalname/) { get; } | Получает каноническое имя свойства, как в [MS-OXPROPS]. Префикс указывает, как свойство идентифицируется: `PidLid` — по числовому идентификатору внутри набора свойств, `PidName` — по строковому имени внутри набора свойств, `PidTag` — по фиксированному 16‑битному идентификатору. |
| [DataType](../../aspose.email.mapi/propertydescriptor/datatype/) { get; } | Получает тип данных значения свойства. |
| [Id](../../aspose.email.mapi/pidtagpropertydescriptor/id/) { get; } | Получает 16‑битный идентификатор свойства. |
| [MultipleValuesDataType](../../aspose.email.mapi/propertydescriptor/multiplevaluesdatatype/) { get; } | Получает значение, указывающее, является ли свойство многозначным. |
| [Name](../../aspose.email.mapi/propertydescriptor/name/) { get; } | Получает альтернативное имя свойства, например `PR_SUBJECT`, или имя именованного свойства. |
| [Tag](../../aspose.email.mapi/pidtagpropertydescriptor/tag/) { get; } | Получает тег свойства: идентификатор в старших 16 битах и тип данных в младших 16 битах. |

## Методы

| Имя | Описание |
| --- | --- |
| override [Equals](../../aspose.email.mapi/pidtagpropertydescriptor/equals/#equals_1)(object) | Определяет, равен ли указанный объект этому дескриптору. |
| override [Equals](../../aspose.email.mapi/pidtagpropertydescriptor/equals/#equals)(PropertyDescriptor) | Определяет, описывает ли указанный дескриптор то же свойство. |
| override [GetHashCode](../../aspose.email.mapi/pidtagpropertydescriptor/gethashcode/)() | Возвращает хеш‑код дескриптора. |
| override [ToString](../../aspose.email.mapi/pidtagpropertydescriptor/tostring/)() | Возвращает строку, описывающую свойство, в формате, принимаемом функцией [`Parse`](../propertydescriptor/parse/). |
| [operator ==](../../aspose.email.mapi/pidtagpropertydescriptor/op_equality/) | Определяет, равны ли указанные объекты друг другу. |
| [explicit operator](../../aspose.email.mapi/pidtagpropertydescriptor/op_explicit/) | Преобразует значение тега в помеченное свойство |
| [operator !=](../../aspose.email.mapi/pidtagpropertydescriptor/op_inequality/) | Определяет, не равны ли указанные объекты друг другу. |

## Замечания

Помеченные свойства имеют идентификаторы от `0x0001` до `0x7FFF`; идентификаторы от `0x8000` и выше назначаются именованным свойствам, которые описываются [`PidLidPropertyDescriptor`](../pidlidpropertydescriptor/) и [`PidNamePropertyDescriptor`](../pidnamepropertydescriptor/). Дескрипторы известных свойств определены в [`KnownPropertyList`](../knownpropertylist/).

### См. также

* class [PropertyDescriptor](../propertydescriptor/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


