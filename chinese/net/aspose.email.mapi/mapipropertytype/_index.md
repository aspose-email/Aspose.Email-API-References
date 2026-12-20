---
title: "枚举 MapiPropertyType"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiPropertyType 枚举。定义属性标签低位 16 位的 MAPI 属性的数据类型"
type: docs
weight: 17570
url: /zh/net/aspose.email.mapi/mapipropertytype/
---
## MapiPropertyType enumeration

定义 MAPI 属性的数据类型：属性标签的低位 16 位。

```csharp
public enum MapiPropertyType
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 未设置。 |
| PT_SHORT | `2` | 一个有符号 16 位整数。等同于 `PT_I2` 和 OLE 类型 `VT_I2`。 |
| PT_LONG | `3` | 有符号或无符号 32 位整数。此属性类型等同于 PT_I4 和 OLE 类型 VT_I4。 |
| PT_ERROR | `10` | SCODE 值；32 位无符号整数。此属性类型等同于 OLE 类型 VT_ERROR。 |
| PT_BOOLEAN | `11` | 16 位布尔值，零表示 FALSE，非零表示 TRUE。此属性类型等同于 OLE 类型 VT_BOOL。 |
| PT_OBJECT | `13` | 指向实现 IUnknown 接口的对象的指针。此属性类型类似于多个 OLE 类型，例如 VT_UNKNOWN。 |
| PT_LONGLONG | `20` | 有符号或无符号 64 位整数。此属性类型等同于 PT_I8 和 OLE 类型 VT_I8。 |
| PT_STRING8 | `30` | 以空字符结尾的 8 位字符字符串。此属性类型等同于 OLE 类型 VT_LPSTR。 |
| PT_UNICODE | `31` | 以空字符结尾的 Unicode（UTF-16LE）字符串。 |
| PT_SYSTIME | `64` | 以 FILETIME 结构形式的 64 位整数日期时间值。此属性类型等同于 OLE 类型 VT_FILETIME。 |
| PT_CLSID | `72` | CLSID 结构值。此属性类型等同于 OLE 类型 VT_CLSID。 |
| PT_SRESTRICTION | `253` | 一个限制：搜索的条件。 |
| PT_ACTIONS | `254` | 规则的操作。 |
| PT_BINARY | `258` | SBinary 结构值，计数的字节数组。 |
| PT_MV_xxx | `4096` | 使任何类型多值化的标志，与该类型组合。 |
| PT_MV_STRING8 | `4126` | 一个计数字段，后跟相应数量的 PT_STRING8 值。 |
| PT_MV_UNICODE | `4127` | 一个计数字段，后跟相应数量的 PT_UNICODE 值。 |
| PT_MV_BINARY | `4354` | 一个计数字段，后跟相应数量的 PT_BINARY 值。 |
| PT_DOUBLE | `5` | 一个 64 位浮点数。 |
| PT_FLOAT | `4` | 一个 32 位浮点数。 |
| PT_MV_FLOAT | `4100` | 一个计数字段，后跟相应数量的 PT_FLOAT 值。 |
| PT_MV_DOUBLE | `4101` | 一个计数字段，后跟相应数量的 PT_DOUBLE 值。 |
| PT_MV_CURRENCY | `4102` | 一个计数字段，后跟相应数量的 PT_CURRENCY 值。 |
| PT_MV_APPTIME | `4103` | 一个计数字段，后跟相应数量的 PtypFloatingTime 值。 |
| PT_MV_LONGLONG | `4116` | 一个计数字段，后跟相应数量的 PT_LONGLONG 值。 |
| PT_MV_CLSID | `4168` | 一个计数字段，后跟相应数量的 PT_CLSID 值。 |
| PT_MV_SHORT | `4098` | 一个计数字段，后跟相应数量的 PT_SHORT 值。 |
| PT_MV_SYSTIME | `4160` | 一个计数字段，后跟相应数量的 PT_SYSTIME 值。 |
| PT_MV_BOOLEAN | `4107` | 一个计数字段，后跟相应数量的 PT_BOOLEAN 值。 |
| PT_SVREID | `251` | 可变大小，16 位（2 字节）计数后跟一个结构。 |
| PT_UNSPECIFIED | `0` | 指示属性类型未知。 |
| PT_NULL | `1` | 指示没有属性值。 |
| PT_MV_LONG | `4099` | 一个计数字段，后跟相应数量的 PT_LONG 值。 |

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


