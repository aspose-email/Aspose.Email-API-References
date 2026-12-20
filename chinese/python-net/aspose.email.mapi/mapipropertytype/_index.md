---
title: "MapiPropertyType"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 1160
url: /zh/python-net/aspose.email.mapi/mapipropertytype/
---

## MapiPropertyType enumeration

表示 MapiProperty 数据的类型。

## Members
| 成员名称 | 描述 |
| :- | :- |
| 无 | 未设置任何值。 |
| SHORT | 有符号 16 位整数。此属性类型与 PT_SHORT 相同，并且等同于 OLE 类型 VT_I2。 |
| LONG | 有符号或无符号 32 位整数。此属性类型与 PT_I4 相同，并且等同于 OLE 类型 VT_I4。 |
| ERROR | SCODE 值；32 位无符号整数。此属性类型与 OLE 类型 VT_ERROR 相同。 |
| BOOLEAN | 16 位布尔值，零等于 FALSE，非零等于 TRUE。此属性类型与 OLE 类型 VT_BOOL 相同。 |
| OBJECT | 指向实现 IUnknown 接口的对象的指针。此属性类型类似于多个 OLE 类型，例如 VT_UNKNOWN。 |
| LONGLONG | 有符号或无符号 64 位整数。此属性类型与 PT_I8 和 OLE 类型 VT_I8 相同。 |
| STRING8 | 以空字符结尾的 8 位字符字符串。此属性类型与 OLE 类型 VT_LPSTR 相同。 |
| UNICODE | PT_UNICODE |
| SYSTIME | 以 FILETIME 结构形式的 64 位整数日期时间值。此属性类型与 OLE 类型 VT_FILETIME 相同。 |
| CLSID | CLSID 结构值。此属性类型与 OLE 类型 VT_CLSID 相同。 |
| SRESTRICTION | PT_SRESTRICTION |
| ACTIONS | PT_ACTIONS |
| BINARY | SBinary 结构值，一个计数的字节数组。 |
| MV_XXX | PT_MV_xxx |
| MV_STRING8 | 一个计数字段，后面跟随相应数量的 PT_STRING8 值。 |
| MV_UNICODE | 一个计数字段，后面跟随相应数量的 PT_UNICODE 值。 |
| MV_BINARY | 一个计数字段，后面跟随相应数量的 PT_BINARY 值。 |
| DOUBLE | 一个 64 位浮点数。 |
| FLOAT | 一个 32 位浮点数。 |
| MV_FLOAT | 一个计数字段，后面跟随相应数量的 PT_FLOAT 值。 |
| MV_DOUBLE | 一个计数字段，后面跟随相应数量的 PT_DOUBLE 值。 |
| MV_CURRENCY | 一个计数字段，后面跟随相应数量的 PT_CURRENCY 值。 |
| MV_APPTIME | 一个计数字段，后面跟随相应数量的 PtypFloatingTime 值。 |
| MV_LONGLONG | 一个计数字段，后面跟随相应数量的 PT_LONGLONG 值。 |
| MV_CLSID | 一个计数字段，后面跟随相应数量的 PT_CLSID 值。 |
| MV_SHORT | 一个计数字段，后面跟随相应数量的 PT_SHORT 值。 |
| MV_SYSTIME | 一个计数字段，后面跟随相应数量的 PT_SYSTIME 值。 |
| MV_BOOLEAN | 一个计数字段，后面跟随相应数量的 PT_BOOLEAN 值。 |
| SVREID | 可变大小，先是一个 16 位（2 字节）计数，随后是一个结构体。 |
| UNSPECIFIED | 指示属性类型未知。 |
| NULL | 指示没有属性值。 |
| MV_LONG | 一个计数字段，后面跟随相应数量的 PT_LONG 值。 |

### 另请参阅

* namespace [aspose.email.mapi](/email/python-net/aspose.email.mapi/)
* assembly [Aspose.Email](/email/python-net/)

