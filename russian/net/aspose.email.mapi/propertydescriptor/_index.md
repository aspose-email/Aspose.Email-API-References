---
title: "Класс PropertyDescriptor"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.PropertyDescriptor. Базовый класс дескрипторов свойств, определяющий идентичность и тип данных свойства MAPI."
type: docs
weight: 17980
url: /ru/net/aspose.email.mapi/propertydescriptor/
---
## PropertyDescriptor class

Базовый класс дескрипторов свойств: идентичность и тип данных свойства MAPI.

```csharp
public abstract class PropertyDescriptor : IEquatable<PropertyDescriptor>
```

## Свойства

| Имя | Описание |
| --- | --- |
| [CanonicalName](../../aspose.email.mapi/propertydescriptor/canonicalname/) { get; } | Получает каноническое имя свойства, как в [MS-OXPROPS]. Префикс указывает, как свойство идентифицируется: `PidLid` — по числовому идентификатору внутри набора свойств, `PidName` — по строковому имени внутри набора свойств, `PidTag` — по фиксированному 16‑битному идентификатору. |
| [DataType](../../aspose.email.mapi/propertydescriptor/datatype/) { get; } | Получает тип данных значения свойства. |
| [MultipleValuesDataType](../../aspose.email.mapi/propertydescriptor/multiplevaluesdatatype/) { get; } | Получает значение, указывающее, является ли свойство многозначным. |
| [Name](../../aspose.email.mapi/propertydescriptor/name/) { get; } | Получает альтернативное имя свойства, например `PR_SUBJECT`, или имя именованного свойства. |
| static [Use8BitStringAsUnicode](../../aspose.email.mapi/propertydescriptor/use8bitstringasunicode/) { get; set; } | Получает или задает значение, указывающее, читаются ли значения `String8` (ANSI) как `String` (Unicode). По умолчанию `true`. |

## Методы

| Имя | Описание |
| --- | --- |
| static [GetInstance](../../aspose.email.mapi/propertydescriptor/getinstance/#getinstance_4)(MapiProperty) | Получает дескриптор свойства MAPI. |
| static [Parse](../../aspose.email.mapi/propertydescriptor/parse/)(string) | Создаёт дескриптор из его строковой формы, возвращаемой `ToString`, например `Tag:'PidTagSubject':0x37:String`. |
| abstract [Equals](../../aspose.email.mapi/propertydescriptor/equals/#equals)(PropertyDescriptor) | Определяет, описывает ли указанный дескриптор то же свойство. |
| static [GetInstance](../../aspose.email.mapi/propertydescriptor/getinstance/#getinstance_3)(long) | Получает дескриптор помеченного свойства по его тегу. |
| static [GetInstance](../../aspose.email.mapi/propertydescriptor/getinstance/#getinstance_2)(int, PropertyDataType) | Получает дескриптор помеченного свойства по его идентификатору и типу данных. |
| static [GetInstance](../../aspose.email.mapi/propertydescriptor/getinstance/#getinstance)(long, PropertyDataType, Guid) | Получает дескриптор именованного свойства по его числовому идентификатору (LID). |
| static [GetInstance](../../aspose.email.mapi/propertydescriptor/getinstance/#getinstance_1)(string, PropertyDataType, Guid) | Получает дескриптор именованного свойства по его имени. |
| [operator ==](../../aspose.email.mapi/propertydescriptor/op_equality/) | Определяет, равны ли указанные объекты друг другу. |
| [operator !=](../../aspose.email.mapi/propertydescriptor/op_inequality/) | Определяет, не равны ли указанные объекты друг другу. |

## Замечания

Используйте [`PidTagPropertyDescriptor`](../pidtagpropertydescriptor/) для помеченных свойств, а [`PidLidPropertyDescriptor`](../pidlidpropertydescriptor/) или [`PidNamePropertyDescriptor`](../pidnamepropertydescriptor/) — для именованных свойств. Описатели известных свойств определены в [`KnownPropertyList`](../knownpropertylist/).

### См. также

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


