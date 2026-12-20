---
title: "Класс MapiNamedProperty"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiNamedProperty. Именованное свойство — свойство MAPI, идентифицируемое по GUID набора свойств и имени или числовому ID, а не по фиксированному тегу"
type: docs
weight: 17470
url: /ru/net/aspose.email.mapi/mapinamedproperty/
---
## MapiNamedProperty class

Именованное свойство: свойство MAPI, идентифицируемое GUID набора свойств и именем или числовым идентификатором, а не фиксированным тегом.

```csharp
public sealed class MapiNamedProperty : MapiProperty
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiNamedProperty](mapinamedproperty/#constructor)() | Инициализирует новый экземпляр класса `MapiNamedProperty`. |
| [MapiNamedProperty](mapinamedproperty/#constructor_1)(INamedPropertyTagProvider, PidLidPropertyDescriptor, object) | Инициализирует новый экземпляр класса `MapiNamedProperty` из дескриптора свойства с числовым ID. |
| [MapiNamedProperty](mapinamedproperty/#constructor_2)(INamedPropertyTagProvider, PidNamePropertyDescriptor, object) | Инициализирует новый экземпляр класса `MapiNamedProperty` из дескриптора свойства с строковым именем. |
| [MapiNamedProperty](mapinamedproperty/#constructor_3)(long, long, Guid, byte[]) | Инициализирует новый экземпляр класса `MapiNamedProperty` для свойства, идентифицированного числовым ID. |
| [MapiNamedProperty](mapinamedproperty/#constructor_4)(long, string, Guid, byte[]) | Инициализирует новый экземпляр класса `MapiNamedProperty` для свойства, идентифицированного строковым именем. |

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [Data](../../aspose.email.mapi/mapiproperty/data/) { get; } | Получает значение свойства в виде байтов. |
| virtual [DataType](../../aspose.email.mapi/mapiproperty/datatype/) { get; } | Получает тип данных свойства: младшие 16 бит [`Tag`](../mapiproperty/tag/). |
| [Descriptor](../../aspose.email.mapi/mapiproperty/descriptor/) { get; } | Получает дескриптор свойства. |
| [Guid](../../aspose.email.mapi/mapinamedproperty/guid/) { get; } | Получает GUID набора свойств, к которому принадлежит свойство. |
| virtual [Identifier](../../aspose.email.mapi/mapiproperty/identifier/) { get; } | Получает ID свойства: старшие 16 бит [`Tag`](../mapiproperty/tag/). |
| [IsNamed](../../aspose.email.mapi/mapiproperty/isnamed/) { get; } | Получает значение, указывающее, является ли свойство именованным. |
| virtual [IsSigned](../../aspose.email.mapi/mapiproperty/issigned/) { get; set; } | Получает или задаёт значение, указывающее, является ли значение знаковым числом. |
| [Kind](../../aspose.email.mapi/mapinamedproperty/kind/) { get; } | Получает способ идентификации свойства в наборе свойств: 0 — по числовому ID, 1 — по строковому имени. |
| [MVEntries](../../aspose.email.mapi/mapiproperty/mventries/) { get; } | Получает значения многозначного свойства. |
| virtual [Name](../../aspose.email.mapi/mapiproperty/name/) { get; } | Получает имя свойства. |
| [NameId](../../aspose.email.mapi/mapinamedproperty/nameid/) { get; } | Получает имя свойства или его числовой ID в шестнадцатеричном виде, когда [`Kind`](./kind/) равно 0. |
| [Oom](../../aspose.email.mapi/mapinamedproperty/oom/) { get; } | Получает имя свойства в модели объектов Outlook, если оно существует; иначе возвращает пустую строку. |
| virtual [PropertyTagName](../../aspose.email.mapi/mapiproperty/propertytagname/) { get; } | Получает имя тега свойства, например `PR_SUBJECT`, если оно известно. |
| virtual [Tag](../../aspose.email.mapi/mapiproperty/tag/) { get; } | Получает тег свойства: ID свойства в старших 16 битах и тип данных в младших 16 битах. |

## Методы

| Имя | Описание |
| --- | --- |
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
| virtual [GetString](../../aspose.email.mapi/mapiproperty/getstring/)() | Получает значение как строку. |
| virtual [GetString](../../aspose.email.mapi/mapiproperty/getstring/)(int) | Получает значение как строку, декодируя ANSI‑строку с указанной кодовой страницей. |
| [GetValue](../../aspose.email.mapi/mapiproperty/getvalue/)() | Получает значение как объект .NET‑типа, соответствующего типу данных. |
| override [ToString](../../aspose.email.mapi/mapiproperty/tostring/)() | Возвращает строку, представляющую свойство. |

## Замечания

Внутри сообщения именованное свойство хранится под тегом, который назначает сообщение. Прочитайте идентификатор свойства с помощью [`Guid`](./guid/), [`Kind`](./kind/) и [`NameId`](./nameid/).

### См. также

* class [MapiProperty](../mapiproperty/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


