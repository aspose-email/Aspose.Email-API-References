---
title: "Перечисление PropertyDataType"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.Mapi.PropertyDataType. Определяет типы данных значений свойств, как указано в MSOXCDATA"
type: docs
weight: 17970
url: /ru/net/aspose.email.mapi/propertydatatype/
---
## PropertyDataType enumeration

Определяет типы данных значений свойств, как указано в [MS-OXCDATA].

```csharp
public enum PropertyDataType
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| Unspecified | `0` | Any: это значение типа свойства соответствует любому типу; сервер MUST вернуть фактический тип в своем ответе. Серверы MUST NOT вернуть этот тип в ответе на запрос клиента, отличный от NspiGetIDsFromNames или запроса RopGetPropertyIdsFromNames ROP ([MS-OXCROPS] раздел 2.2.8.1). Имя спецификации: PtypUnspecified; Альтернативные имена: PT_UNSPECIFIED; |
| Null | `1` | None: Это свойство является заполнительным. Имя спецификации: PtypNull; Альтернативные имена: PT_NULL; |
| Integer16 | `2` | 2 байта; 16‑битное целое число. Имя спецификации: PtypInteger16; Альтернативные имена: PT_SHORT, PT_I2, i2, ui2; |
| Integer32 | `3` | 4 байта; 32‑битное целое число. Имя спецификации: PtypInteger32; Альтернативные имена: PT_LONG, PT_I4, int, ui4; |
| Floating32 | `4` | 4 байта; 32‑битное число с плавающей точкой. Имя спецификации: PtypFloating32; Альтернативные имена: PT_FLOAT, PT_R4, float, r4; |
| Floating64 | `5` | 8 байт; 64-битное число с плавающей запятой Specification name: PtypFloating64; Alternate names: PT_DOUBLE, PT_R8, r8; |
| Currency | `6` | 8 байт; 64-битное знаковое масштабированное целое, представляющее десятичное валютное значение с четырьмя знаками после запятой Specification name: PtypCurrency; Alternate names: PT_CURRENCY, fixed.14.4; |
| FloatingTime | `7` | 8 байт; 64-битное число с плавающей запятой, в котором целая часть представляет количество дней, прошедших с 30 декабря 1899 года, а дробная часть — долю дня с полуночи Specification name: PtypFloatingTime; Alternate names: PT_APPTIME; Дата представлена целочисленными приращениями, начиная с полуночи 30 декабря 1899 года как нулевого времени. Время представлено долей дня, прошедшей с предыдущей полуночи. Например, 6:00 утра 4 января 1900 года будет представлено значением 5.25 (5 и 1/4 дня после 30 декабря 1899 года). |
| ErrorCode | `10` | 4 байта; 32-битное целое, кодирующее информацию об ошибке Specification name: PtypErrorCode; Alternate names: PT_ERROR; |
| Boolean | `11` | 1 байт; ограничено значениями 1 или 0 Specification name: PtypBoolean; Alternate names: PT_BOOLEAN. bool; |
| Integer64 | `20` | 8 байт; 64-битное целое Specification name: PtypInteger64; Alternate names: PT_LONGLONG, PT_I8, i8, ui8; |
| String | `31` | Переменного размера; строка символов Unicode в кодировке UTF-16LE с завершающим нулевым символом (0x0000). Specification name: PtypString; Alternate names: PT_UNICODE, string; |
| String8 | `30` | Переменного размера; строка многобайтовых символов во внешне заданной кодировке с завершающим нулевым символом (один байт 0). Specification name: PtypString8; Alternate names: PT_STRING8; |
| Time | `64` | 8 байт; 64-битное целое, представляющее количество 100-наносекундных интервалов, прошедших с 1 января 1601 года Specification name: PtypTime; Alternate names: PT_SYSTIME, time, datetime, datetime.tz, datetime.rfc1123, Date, time, time.tz; |
| Guid | `72` | 16 байт; GUID с полями Data1, Data2 и Data3 в формате little-endian Specification name: PtypGuid; Alternate names: PT_CLSID, UUID; |
| ServerId | `251` | Переменного размера; 16-битное поле COUNT, за которым следует структура Specification name: PtypServerId; Alternate names: PT_SVREID; |
| Restriction | `253` | Переменного размера; массив байтов, представляющий одну или несколько структур Restriction Specification name: PtypRestriction; Alternate names: PT_SRESTRICT; |
| RuleAction | `254` | Переменного размера; 16-битное поле COUNT, за которым следует указанное количество структур действий правила Specification name: PtypRuleAction; Alternate names: PT_ACTIONS; |
| Binary | `258` | Переменного размера; поле COUNT, за которым следует указанное количество байтов. Specification name: PtypBinary; Alternate names: PT_BINARY; |
| MultipleInteger16 | `4098` | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypInteger16. Specification name: PtypMultipleInteger16; Alternate names: PT_MV_SHORT, PT_MV_I2, mv.i2; |
| MultipleInteger32 | `4099` | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypInteger32. Specification name: PtypMultipleInteger32; Alternate names: PT_MV_LONG, PT_MV_I4, mv.i4; |
| MultipleFloating32 | `4100` | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypFloating32. Specification name: PtypMultipleFloating32; Alternate names: PT_MV_FLOAT, PT_MV_R4, mv.float; |
| MultipleFloating64 | `4101` | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypFloating64. Specification name: PtypMultipleFloating64; Alternate names: PT_MV_DOUBLE, PT_MV_R8; |
| MultipleCurrency | `4102` | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypCurrency. Specification name: PtypMultipleCurrency; Alternate names: PT_MV_CURRENCY, mv.fixed.14.4; |
| MultipleFloatingTime | `4103` | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypFloatingTime. Specification name: PtypMultipleFloatingTime; Alternate names: PT_MV_APPTIME; |
| MultipleBoolean | `4107` | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypBoolean. Specification name: PtypMultipleBoolean; Alternate names: PT_MV_BOOLEAN; |
| MultipleInteger64 | `4116` | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypInteger64. Specification name: PtypMultipleInteger64; Alternate names: PT_MV_I8, PT_MV_LONGLONG; |
| MultipleString | `4127` | Переменного размера; поле COUNT, за которым следует указанное количество значений PtypString. Specification name: PtypMultipleString; Alternate names: PT_MV_UNICODE; |
| MultipleString8 | `4126` | Переменный размер; поле COUNT, за которым следует указанное количество значений PtypString8. Имя спецификации: PtypMultipleString8; Альтернативные имена: PT_MV_STRING8, mv.string; |
| MultipleTime | `4160` | Переменный размер; поле COUNT, за которым следует указанное количество значений PtypTime. Имя спецификации: PtypMultipleTime; Альтернативные имена: PT_MV_SYSTIME; |
| MultipleGuid | `4168` | Переменный размер; поле COUNT, за которым следует указанное количество значений PtypGuid. Имя спецификации: PtypMultipleGuid; Альтернативные имена: PT_MV_CLSID, mv.uuid; |
| MultipleBinary | `4354` | Переменный размер; поле COUNT, за которым следует указанное количество значений PtypBinary. Имя спецификации: PtypMultipleBinary; Альтернативные имена: PT_MV_BINARY, mv.bin.hex; |
| Object | `13` | Значение свойства является объектом Component Object Model (COM). Имя спецификации: PtypObject или PtypEmbeddedTable; Альтернативные имена: PT_OBJECT; |

### См. также

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


