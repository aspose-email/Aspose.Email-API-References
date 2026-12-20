---
title: "Класс MapiProperty"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiProperty. Свойство MAPI — значение, идентифицируемое тегом, которое содержит идентификатор свойства и тип данных"
type: docs
weight: 17520
url: /ru/net/aspose.email.mapi/mapiproperty/
---
## MapiProperty class

Свойство MAPI: значение, идентифицируемое тегом, которое содержит идентификатор свойства и тип данных.

```csharp
public class MapiProperty
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiProperty](mapiproperty/#constructor_2)(long) | Инициализирует новый экземпляр класса `MapiProperty` без значения. |
| [MapiProperty](mapiproperty/#constructor_3)(long, byte[]) | Инициализирует новый экземпляр класса `MapiProperty` с бинарным значением. |
| [MapiProperty](mapiproperty/#constructor_5)(long, IList&lt;object&gt;) | Инициализирует новый экземпляр класса `MapiProperty` с несколькими значениями для многозначного свойства (PT_MV_*). |
| [MapiProperty](mapiproperty/#constructor)(PidLidPropertyDescriptor, object) | Инициализирует новый экземпляр класса `MapiProperty` из дескриптора свойства. |
| [MapiProperty](mapiproperty/#constructor_1)(PidTagPropertyDescriptor, object) | Инициализирует новый экземпляр класса `MapiProperty` из дескриптора свойства. |
| [MapiProperty](mapiproperty/#constructor_4)(long, long, byte[]) | Инициализирует новый экземпляр класса `MapiProperty` с бинарным значением и флагом подписанности. |
| [MapiProperty](mapiproperty/#constructor_6)(string, long, long, byte[]) | Инициализирует новый экземпляр класса `MapiProperty` с именем, бинарным значением и флагом подписанности. |

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [Data](../../aspose.email.mapi/mapiproperty/data/) { get; } | Получает значение свойства в виде байтов. |
| virtual [DataType](../../aspose.email.mapi/mapiproperty/datatype/) { get; } | Получает тип данных свойства: младшие 16 бит [`Tag`](./tag/). |
| [Descriptor](../../aspose.email.mapi/mapiproperty/descriptor/) { get; } | Получает дескриптор свойства. |
| virtual [Identifier](../../aspose.email.mapi/mapiproperty/identifier/) { get; } | Получает идентификатор свойства: старшие 16 бит [`Tag`](./tag/). |
| [IsNamed](../../aspose.email.mapi/mapiproperty/isnamed/) { get; } | Получает значение, указывающее, является ли свойство именованным. |
| virtual [IsSigned](../../aspose.email.mapi/mapiproperty/issigned/) { get; set; } | Получает или задаёт значение, указывающее, является ли значение знаковым числом. |
| [MVEntries](../../aspose.email.mapi/mapiproperty/mventries/) { get; } | Получает значения многозначного свойства. |
| virtual [Name](../../aspose.email.mapi/mapiproperty/name/) { get; } | Получает имя свойства. |
| virtual [PropertyTagName](../../aspose.email.mapi/mapiproperty/propertytagname/) { get; } | Получает имя тега свойства, например `PR_SUBJECT`, если оно известно. |
| virtual [Tag](../../aspose.email.mapi/mapiproperty/tag/) { get; } | Получает тег свойства: ID свойства в старших 16 битах и тип данных в младших 16 битах. |

## Методы

| Имя | Описание |
| --- | --- |
| static [CreateMapiPropertyFromBytes](../../aspose.email.mapi/mapiproperty/createmapipropertyfrombytes/)(long, byte[]) | Создает свойство с бинарным значением. |
| static [CreateMapiPropertyFromDateTime](../../aspose.email.mapi/mapiproperty/createmapipropertyfromdatetime/)(long, DateTime) | Создает свойство со значением даты и времени. |
| static [CreateMapiPropertyFromLong](../../aspose.email.mapi/mapiproperty/createmapipropertyfromlong/#createmapipropertyfromlong)(long, long) | Создает свойство с целочисленным значением. |
| static [CreateMapiPropertyFromLong](../../aspose.email.mapi/mapiproperty/createmapipropertyfromlong/#createmapipropertyfromlong_1)(long, long, long) | Создает свойство с целочисленным значением и флагом знака. |
| virtual [GetBoolean](../../aspose.email.mapi/mapiproperty/getboolean/)() | Получает значение как Boolean. |
| virtual [GetCurrency](../../aspose.email.mapi/mapiproperty/getcurrency/)() | Получает значение свойства валюты. |
| virtual [GetDateTime](../../aspose.email.mapi/mapiproperty/getdatetime/)() | Получает значение свойства даты и времени (PT_SYSTIME). |
| virtual [GetDouble](../../aspose.email.mapi/mapiproperty/getdouble/)() | Получает значение как 64‑битное число с плавающей запятой. |
| virtual [GetFloat](../../aspose.email.mapi/mapiproperty/getfloat/)() | Получает значение как 32‑битное число с плавающей запятой. |
| virtual [GetFloatingDate](../../aspose.email.mapi/mapiproperty/getfloatingdate/)() | Получает значение свойства плавающей даты (PT_APPTIME): количество дней, прошедших с 30 декабря 1899 года. |
| virtual [GetGuid](../../aspose.email.mapi/mapiproperty/getguid/)() | Получает значение как GUID. |
| virtual [GetInt32](../../aspose.email.mapi/mapiproperty/getint32/)() | Получает значение как 32‑битное целое число. |
| virtual [GetLong](../../aspose.email.mapi/mapiproperty/getlong/)() | Получает значение как 64‑битное целое число. |
| virtual [GetShort](../../aspose.email.mapi/mapiproperty/getshort/)() | Получает значение как 16‑битное целое число. |
| virtual [GetString](../../aspose.email.mapi/mapiproperty/getstring/#getstring)() | Получает значение как строку. |
| virtual [GetString](../../aspose.email.mapi/mapiproperty/getstring/#getstring_1)(int) | Получает значение как строку, декодируя ANSI‑строку с указанной кодовой страницей. |
| [GetValue](../../aspose.email.mapi/mapiproperty/getvalue/)() | Получает значение как объект .NET‑типа, соответствующего типу данных. |
| override [ToString](../../aspose.email.mapi/mapiproperty/tostring/)() | Возвращает строку, представляющую свойство. |

## Замечания

Значение хранится в виде байтов в [`Data`](./data/). Читайте его с помощью типизированных геттеров, таких как [`GetString`](./getstring/), [`GetInt32`](./getint32/) или [`GetDateTime`](./getdatetime/), либо с помощью [`GetValue`](./getvalue/), который возвращает объект соответствующего .NET‑типа.

### См. также

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


