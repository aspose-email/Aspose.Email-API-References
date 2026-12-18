---
title: "MapiPropertyType 枚举"
linktitle: "MapiPropertyType"
articleTitle: "MapiPropertyType"
second_title: "Aspose.Email for C++"
description: "表示 MapiProperty 数据的数据类型。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi/mapipropertytype/
---

## MapiPropertyType enumeration (33 values)

表示 MapiProperty 数据的数据类型。

| 值 | 描述 |
| --- | --- |
| 无 | 未设置任何值。 |
| PT_SHORT | 有符号 16 位整数。此属性类型与 PT_SHORT 和 OLE 类型 VT_I2 相同。 |
| PT_LONG | 有符号或无符号 32 位整数。此属性类型与 PT_I4 和 OLE 类型 VT_I4 相同。 |
| PT_ERROR | SCODE 值；32 位无符号整数。此属性类型与 OLE 类型 VT_ERROR 相同。 |
| PT_BOOLEAN | 16 位布尔值，零等于 FALSE，非零等于 TRUE。此属性类型与 OLE 类型 VT_BOOL 相同。 |
| PT_OBJECT | 指向实现 IUnknown 接口的对象的指针。此属性类型类似于多个 OLE 类型，例如 VT_UNKNOWN。 |
| PT_LONGLONG | 有符号或无符号 64 位整数。此属性类型与 PT_I8 和 OLE 类型 VT_I8 相同。 |
| PT_STRING8 | 以空字符结尾的 8 位字符字符串。此属性类型与 OLE 类型 VT_LPSTR 相同。 |
| PT_UNICODE | PT_UNICODE |
| PT_SYSTIME | 以 FILETIME 结构形式表示的 64 位整数日期时间值。此属性类型与 OLE 类型 VT_FILETIME 相同。 |
| PT_CLSID | CLSID 结构值。此属性类型与 OLE 类型 VT_CLSID 相同。 |
| PT_SRESTRICTION | PT_SRESTRICTION |
| PT_ACTIONS | PT_ACTIONS |
| PT_BINARY | SBinary 结构值，一个计数的字节数组。 |
| PT_MV_xxx | PT_MV_xxx |
| PT_MV_STRING8 | 一个计数字段，后面跟随相应数量的 PT_STRING8 值。 |
| PT_MV_UNICODE | 一个计数字段，后面跟随相应数量的 PT_UNICODE 值。 |
| PT_MV_BINARY | 一个计数字段，后面跟随相应数量的 PT_BINARY 值。 |
| PT_DOUBLE | 一个 64 位浮点数。 |
| PT_FLOAT | 一个 32 位浮点数。 |
| PT_MV_FLOAT | 一个计数字段，后面跟随相应数量的 PT_FLOAT 值。 |
| PT_MV_DOUBLE | 一个计数字段，后面跟随相应数量的 PT_DOUBLE 值。 |
| PT_MV_CURRENCY | 一个计数字段，后面跟随相应数量的 PT_CURRENCY 值。 |
| PT_MV_APPTIME | 一个计数字段，后面跟随相应数量的 PtypFloatingTime 值。 |
| PT_MV_LONGLONG | 一个计数字段，后面跟随相应数量的 PT_LONGLONG 值。 |
| PT_MV_CLSID | 一个计数字段，后面跟随相应数量的 PT_CLSID 值。 |
| PT_MV_SHORT | 一个计数字段，后面跟随相应数量的 PT_SHORT 值。 |
| PT_MV_SYSTIME | 一个计数字段，后面跟随相应数量的 PT_SYSTIME 值。 |
| PT_MV_BOOLEAN | 一个计数字段，后面跟随相应数量的 PT_BOOLEAN 值。 |
| PT_SVREID | 可变大小，先是一个 16 位（2 字节）计数，后面跟随一个结构。 |
| PT_UNSPECIFIED | 指示属性类型未知。 |
| PT_NULL | 指示没有属性值。 |
| PT_MV_LONG | 一个计数字段，后面跟随相应数量的 PT_LONG 值。 |

