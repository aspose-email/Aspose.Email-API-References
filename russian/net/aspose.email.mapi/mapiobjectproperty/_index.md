---
title: "Класс MapiObjectProperty"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiObjectProperty. Объект, встроенный во вложение, например вложенное сообщение Outlook или OLE‑документ."
type: docs
weight: 17500
url: /ru/net/aspose.email.mapi/mapiobjectproperty/
---
## MapiObjectProperty class

Объект, встроенный во вложение, например вложенное сообщение Outlook или документ OLE.

```csharp
public class MapiObjectProperty : MapiProperty
```

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [Data](../../aspose.email.mapi/mapiproperty/data/) { get; } | Получает значение свойства в виде байтов. |
| virtual [DataType](../../aspose.email.mapi/mapiproperty/datatype/) { get; } | Получает тип данных свойства: младшие 16 бит [`Tag`](../mapiproperty/tag/). |
| [Descriptor](../../aspose.email.mapi/mapiproperty/descriptor/) { get; } | Получает дескриптор свойства. |
| [DocumentName](../../aspose.email.mapi/mapiobjectproperty/documentname/) { get; } | Получает имя встроенного документа. |
| virtual [Identifier](../../aspose.email.mapi/mapiproperty/identifier/) { get; } | Получает ID свойства: старшие 16 бит [`Tag`](../mapiproperty/tag/). |
| [IsNamed](../../aspose.email.mapi/mapiproperty/isnamed/) { get; } | Получает значение, указывающее, является ли свойство именованным. |
| [IsOutlookMessage](../../aspose.email.mapi/mapiobjectproperty/isoutlookmessage/) { get; } | Получает значение, указывающее, является ли объект сообщением Outlook. |
| virtual [IsSigned](../../aspose.email.mapi/mapiproperty/issigned/) { get; set; } | Получает или задаёт значение, указывающее, является ли значение знаковым числом. |
| [MVEntries](../../aspose.email.mapi/mapiproperty/mventries/) { get; } | Получает значения многозначного свойства. |
| virtual [Name](../../aspose.email.mapi/mapiproperty/name/) { get; } | Получает имя свойства. |
| [OleDocumentFormat](../../aspose.email.mapi/mapiobjectproperty/oledocumentformat/) { get; } | Получает формат встроенного OLE‑документа, например документа Word или листа Excel. |
| [Properties](../../aspose.email.mapi/mapiobjectproperty/properties/) { get; } | Получает свойства MAPI встроенного объекта. |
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
| [ToMapiMessage](../../aspose.email.mapi/mapiobjectproperty/tomapimessage/)() | Получает встроенное сообщение Outlook. |
| override [ToString](../../aspose.email.mapi/mapiproperty/tostring/)() | Возвращает строку, представляющую свойство. |

## Замечания

Возвращается методом [`ObjectData`](../mapiattachment/objectdata/). Для вложенного сообщения [`IsOutlookMessage`](./isoutlookmessage/) равно `true`, и [`ToMapiMessage`](./tomapimessage/) возвращает его.

### См. также

* class [MapiProperty](../mapiproperty/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


