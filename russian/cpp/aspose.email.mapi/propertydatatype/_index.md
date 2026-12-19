---
title: "PropertyDataType Enum"
linktitle: "PropertyDataType"
articleTitle: "PropertyDataType"
second_title: "Aspose.Email for C++"
description: "[MS-OXCDATA]: Структуры данных"
type: docs
weight: 10
url: /ru/cpp/aspose.email.mapi/propertydatatype/
---

## PropertyDataType enumeration (33 values)

[MS-OXCDATA]: Data Structures

| Значение | Описание |
| --- | --- |
| Не указано | Любой: значение типа свойства соответствует любому типу; сервер ДОЛЖЕН вернуть фактический тип в своем ответе. Серверы НЕ ДОЛЖНЫ возвращать этот тип в ответе на запрос клиента, отличный от NspiGetIDsFromNames или RopGetPropertyIdsFromNames ROP‑запроса ([MS-OXCROPS] section 2.2.8.1). Specification name: PtypUnspecified; Alternate names: PT_UNSPECIFIED; |
| Null | Отсутствует: Это свойство является заполнителем. Specification name: PtypNull; Alternate names: PT_NULL; |
| Integer16 | 2 байта; 16‑битное целое число Specification name: PtypInteger16; Alternate names: PT_SHORT, PT_I2, i2, ui2; |
| Integer32 | 4 байта; 32‑битное целое число Specification name: PtypInteger32; Alternate names: PT_LONG, PT_I4, int, ui4; |
| Floating32 | 4 байта; 32‑битное число с плавающей точкой Specification name: PtypFloating32; Alternate names: PT_FLOAT, PT_R4, float, r4; |
| Floating64 | 8 байт; 64‑битное число с плавающей точкой Specification name: PtypFloating64; Alternate names: PT_DOUBLE, PT_R8, r8; |
| Currency | 8 байт; 64‑битное знаковое масштабируемое целое, представляющее десятичное денежное значение с четырьмя знаками после запятой Specification name: PtypCurrency; Alternate names: PT_CURRENCY, fixed.14.4; |
| FloatingTime | 8 байт; 64‑битное число с плавающей точкой, в котором целая часть представляет количество дней, прошедших с 30 декабря 1899 года, а дробная часть представляет долю дня с полуночи. Specification name: PtypFloatingTime; Alternate names: PT_APPTIME; Информация о дате представлена целыми увеличениями, начиная с полуночи 30 декабря 1899 года как нулевого времени. Информация о времени представлена долей дня, прошедшего с предыдущей полуночи. Например, 6:00 утра 4 января 1900 года будет представлена значением 5.25 (5 и ¼ дня после 30 декабря 1899). |
| ErrorCode | 4 байта; 32‑битное целое, кодирующее информацию об ошибке Specification name: PtypErrorCode; Alternate names: PT_ERROR; |
| Boolean | 1 байт; ограничено значениями 1 или 0 Specification name: PtypBoolean; Alternate names: PT_BOOLEAN. bool; |
| Integer64 | 8 байт; 64‑битное целое число Specification name: PtypInteger64; Alternate names: PT_LONGLONG, PT_I8, i8, ui8; |
| Строка | Variable size; a string of Unicode characters in UTF-16LE format encoding with terminating null character (0x0000). Specification name: PtypString; Alternate names: PT_UNICODE, string; |
| String8 | Переменного размера; строка многобайтовых символов во внешне заданной кодировке с завершающим нулевым символом (один байт 0). Specification name: PtypString8; Alternate names: PT_STRING8; |
| Время | 8 байт; 64-битное целое, представляющее количество интервалов по 100 наносекунд, прошедших с 1 января 1601 г. Specification name: PtypTime; Alternate names: PT_SYSTIME, time, datetime, datetime.tz, datetime.rfc1123, Date, time, time.tz; |
| GUID | 16 байт; GUID с полями Data1, Data2 и Data3 в формате little-endian Specification name: PtypGuid; Alternate names: PT_CLSID, UUID; |
| ServerId | Переменного размера; 16-битное поле COUNT, за которым следует структура Specification name: PtypServerId; Alternate names: PT_SVREID; |
| Ограничение | Переменного размера; массив байтов, представляющий одну или несколько структур Restriction Specification name: PtypRestriction; Alternate names: PT_SRESTRICT; |
| RuleAction | Переменного размера; 16-битное поле COUNT, за которым следует указанное количество структур действий правила Specification name: PtypRuleAction; Alternate names: PT_ACTIONS; |
| Binary | Переменного размера; поле COUNT, за которым следует указанное количество байтов. Specification name: PtypBinary; Alternate names: PT_BINARY; |
| MultipleInteger16 | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypInteger16. Specification name: PtypMultipleInteger16; Alternate names: PT_MV_SHORT, PT_MV_I2, mv.i2; |
| MultipleInteger32 | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypInteger32. Specification name: PtypMultipleInteger32; Alternate names: PT_MV_LONG, PT_MV_I4, mv.i4; |
| MultipleFloating32 | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypFloating32. Specification name: PtypMultipleFloating32; Alternate names: PT_MV_FLOAT, PT_MV_R4, mv.float; |
| MultipleFloating64 | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypFloating64. Specification name: PtypMultipleFloating64; Alternate names: PT_MV_DOUBLE, PT_MV_R8; |
| MultipleCurrency | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypCurrency. Specification name: PtypMultipleCurrency; Alternate names: PT_MV_CURRENCY, mv.fixed.14.4; |
| MultipleFloatingTime | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypFloatingTime. Specification name: PtypMultipleFloatingTime; Alternate names: PT_MV_APPTIME; |
| MultipleBoolean | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypBoolean. Имя спецификации: PtypMultipleBoolean; Альтернативные имена: PT_MV_BOOLEAN; |
| MultipleInteger64 | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypInteger64. Имя спецификации: PtypMultipleInteger64; Альтернативные имена: PT_MV_I8, PT_MV_LONGLONG; |
| MultipleString | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypString. Имя спецификации: PtypMultipleString; Альтернативные имена: PT_MV_UNICODE; |
| MultipleString8 | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypString8. Имя спецификации: PtypMultipleString8; Альтернативные имена: PT_MV_STRING8, mv.string; |
| MultipleTime | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypTime. Имя спецификации: PtypMultipleTime; Альтернативные имена: PT_MV_SYSTIME; |
| MultipleGuid | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypGuid. Имя спецификации: PtypMultipleGuid; Альтернативные имена: PT_MV_CLSID, mv.uuid; |
| MultipleBinary | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypBinary. Имя спецификации: PtypMultipleBinary; Альтернативные имена: PT_MV_BINARY, mv.bin.hex; |
| Object | Значение свойства является объектом Component Object Model (COM). Имя спецификации: PtypObject или PtypEmbeddedTable; Альтернативные имена: PT_OBJECT; |

