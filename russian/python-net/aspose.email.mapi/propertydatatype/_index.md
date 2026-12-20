---
title: "PropertyDataType"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 1300
url: /ru/python-net/aspose.email.mapi/propertydatatype/
---

## PropertyDataType enumeration

[MS-OXCDATA]: Data Structures

## Members
| Имя члена | Описание |
| :- | :- |
| НЕУКАЗАНО | Any: значение этого типа свойства соответствует любому типу; <br/>            сервер ДОЛЖЕН вернуть фактический тип в своем ответе. <br/>            Серверы НЕ ДОЛЖНЫ возвращать этот тип в ответ на запрос клиента, отличный от NspiGetIDsFromNames <br/>            или запроса RopGetPropertyIdsFromNames ROP ([MS-OXCROPS] раздел 2.2.8.1).<br/>            Название спецификации: PtypUnspecified; Альтернативные имена: PT_UNSPECIFIED; |
| NULL | None: Это свойство является заполнителем. <br/>            Название спецификации: PtypNull; Альтернативные имена: PT_NULL; |
| INTEGER16 | 2 байта; 16‑битное целое число <br/>            Название спецификации: PtypInteger16; Альтернативные имена: PT_SHORT, PT_I2, i2, ui2; |
| INTEGER32 | 4 байта; 32‑битное целое число <br/>            Название спецификации: PtypInteger32; Альтернативные имена: PT_LONG, PT_I4, int, ui4; |
| FLOATING32 | 4 байта; 32‑битное число с плавающей точкой<br/>            Название спецификации: PtypFloating32; Альтернативные имена: PT_FLOAT, PT_R4, float, r4; |
| FLOATING64 | 8 байт; 64‑битное число с плавающей точкой <br/>            Название спецификации: PtypFloating64; Альтернативные имена: PT_DOUBLE, PT_R8, r8; |
| CURRENCY | 8 байт; 64‑битное знаковое, <br/>            масштабированное целочисленное представление десятичного денежного значения, <br/>            с четырьмя знаками после запятой<br/>            Название спецификации: PtypCurrency; Альтернативные имена: PT_CURRENCY, fixed.14.4; |
| FLOATING_TIME | 8 байт; 64‑битное число с плавающей точкой, где целая часть представляет количество дней, прошедших с 30 декабря 1899 г., <br/>            а дробная часть представляет долю дня с полуночи<br/>            Название спецификации: PtypFloatingTime; Альтернативные имена: PT_APPTIME;<br/>            Дата представлена целыми увеличениями, начиная с полуночи 30 декабря 1899 г. как нулевого времени. <br/>            Время представлено долей дня, прошедшего с предыдущей полуночи. <br/>            Например, 6:00 утра 4 января 1900 г. будет представлено значением 5.25 (5 и 1/4 дня после 30 декабря 1899 г.). |
| ERROR_CODE | 4 байта; 32‑битное целое число, кодирующее информацию об ошибке <br/>            Название спецификации: PtypErrorCode; Альтернативные имена: PT_ERROR; |
| BOOLEAN | 1 байт; ограничено значениями 1 или 0 <br/>            Название спецификации: PtypBoolean; Альтернативные имена: PT_BOOLEAN. bool; |
| INTEGER64 | 8 байт; 64‑битное целое число  <br/>            Название спецификации: PtypInteger64; Альтернативные имена: PT_LONGLONG, PT_I8, i8, ui8; |
| STRING | Переменного размера; строка Unicode‑символов в кодировке UTF-16LE с завершающим нулевым символом (0x0000).<br/>            Название спецификации: PtypString; Альтернативные имена: PT_UNICODE, string; |
| STRING8 | Переменного размера; строка многобайтовых символов во внешне заданной кодировке с завершающим нулевым символом (один байт 0).<br/>            Specification name: PtypString8; Alternate names: PT_STRING8; |
| ВРЕМЯ | 8 байт; 64‑битное целое, представляющее количество интервалов по 100 наносекунд, прошедших с 1 января 1601 года <br/>            Specification name: PtypTime; Alternate names: PT_SYSTIME, time, datetime, datetime.tz, datetime.rfc1123, Date, time, time.tz; |
| GUID | 16 байт; GUID с полями Data1, Data2 и Data3 в формате little-endian <br/>            Specification name: PtypGuid; Alternate names: PT_CLSID, UUID; |
| SERVER_ID | Переменного размера; поле COUNT размером 16 бит, за которым следует структура <br/>            Specification name: PtypServerId; Alternate names: PT_SVREID; |
| RESTRICTION | Переменного размера; массив байтов, представляющий одну или несколько структур Restriction <br/>            Specification name: PtypRestriction; Alternate names: PT_SRESTRICT; |
| RULE_ACTION | Переменного размера; поле COUNT размером 16 бит, за которым следует указанное количество структур действия правила <br/>            Specification name: PtypRuleAction; Alternate names: PT_ACTIONS; |
| BINARY | Переменного размера; поле COUNT, за которым следует указанное количество байтов. <br/>            Specification name: PtypBinary; Alternate names: PT_BINARY; |
| MULTIPLE_INTEGER16 | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypInteger16. <br/>            Specification name: PtypMultipleInteger16; Alternate names: PT_MV_SHORT, PT_MV_I2, mv.i2; |
| MULTIPLE_INTEGER32 | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypInteger32. <br/>            Specification name: PtypMultipleInteger32; Alternate names: PT_MV_LONG, PT_MV_I4, mv.i4; |
| MULTIPLE_FLOATING32 | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypFloating32. <br/>            Specification name: PtypMultipleFloating32; Alternate names: PT_MV_FLOAT, PT_MV_R4, mv.float; |
| MULTIPLE_FLOATING64 | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypFloating64. <br/>            Specification name: PtypMultipleFloating64; Alternate names: PT_MV_DOUBLE, PT_MV_R8; |
| MULTIPLE_CURRENCY | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypCurrency. <br/>            Specification name: PtypMultipleCurrency; Alternate names: PT_MV_CURRENCY, mv.fixed.14.4; |
| MULTIPLE_FLOATING_TIME | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypFloatingTime. <br/>            Specification name: PtypMultipleFloatingTime; Alternate names: PT_MV_APPTIME; |
| MULTIPLE_BOOLEAN | Переменный размер; поле COUNT, за которым следует указанное количество значений PtypBoolean. <br/>            Имя спецификации: PtypMultipleBoolean; Альтернативные имена: PT_MV_BOOLEAN; |
| MULTIPLE_INTEGER64 | Переменный размер; поле COUNT, за которым следует указанное количество значений PtypInteger64. <br/>            Имя спецификации: PtypMultipleInteger64; Альтернативные имена: PT_MV_I8, PT_MV_LONGLONG; |
| MULTIPLE_STRING | Переменный размер; поле COUNT, за которым следует указанное количество значений PtypString. <br/>            Имя спецификации: PtypMultipleString; Альтернативные имена: PT_MV_UNICODE; |
| MULTIPLE_STRING8 | Переменный размер; поле COUNT, за которым следует указанное количество значений PtypString8. <br/>            Имя спецификации: PtypMultipleString8; Альтернативные имена: PT_MV_STRING8, mv.string; |
| MULTIPLE_TIME | Переменный размер; поле COUNT, за которым следует указанное количество значений PtypTime. <br/>            Имя спецификации: PtypMultipleTime; Альтернативные имена: PT_MV_SYSTIME; |
| MULTIPLE_GUID | Переменный размер; поле COUNT, за которым следует указанное количество значений PtypGuid. <br/>            Имя спецификации: PtypMultipleGuid; Альтернативные имена: PT_MV_CLSID, mv.uuid; |
| MULTIPLE_BINARY | Переменный размер; поле COUNT, за которым следует указанное количество значений PtypBinary. <br/>            Имя спецификации: PtypMultipleBinary; Альтернативные имена: PT_MV_BINARY, mv.bin.hex; |
| OBJECT | Значение свойства является объектом Component Object Model (COM). <br/>            Имя спецификации: PtypObject or PtypEmbeddedTable; Альтернативные имена: PT_OBJECT; |

### См. также

* namespace [aspose.email.mapi](/email/python-net/aspose.email.mapi/)
* assembly [Aspose.Email](/email/python-net/)

