---
title: "PropertyDataType 枚举"
linktitle: "PropertyDataType"
articleTitle: "PropertyDataType"
second_title: "Aspose.Email for C++"
description: "[MS-OXCDATA]：数据结构"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi/propertydatatype/
---

## PropertyDataType enumeration (33 values)

[MS-OXCDATA]: Data Structures

| 值 | 描述 |
| --- | --- |
| 未指定 | Any：此属性类型值匹配任何类型；服务器必须在响应中返回实际类型。服务器不得在除 NspiGetIDsFromNames 或 RopGetPropertyIdsFromNames ROP 请求（[MS-OXCROPS] 第 2.2.8.1 节）之外的客户端请求中返回此类型。规范名称：PtypUnspecified；别名：PT_UNSPECIFIED； |
| Null | None：此属性是占位符。规范名称：PtypNull；别名：PT_NULL； |
| Integer16 | 2 字节；一个 16 位整数 规范名称：PtypInteger16；别名：PT_SHORT, PT_I2, i2, ui2； |
| Integer32 | 4 字节；一个 32 位整数 规范名称：PtypInteger32；别名：PT_LONG, PT_I4, int, ui4； |
| Floating32 | 4 字节；一个 32 位浮点数 规范名称：PtypFloating32；别名：PT_FLOAT, PT_R4, float, r4； |
| Floating64 | 8 字节；一个 64 位浮点数 规范名称：PtypFloating64；别名：PT_DOUBLE, PT_R8, r8； |
| Currency | 8 字节；一个 64 位有符号、缩放的整数，用于表示十进制货币值，小数点右侧保留四位 规范名称：PtypCurrency；别名：PT_CURRENCY, fixed.14.4； |
| FloatingTime | 8 字节；一个 64 位浮点数，其中整数部分表示自 1899 年 12 月 30 日起的天数，小数部分表示自午夜起的天数小数。规范名称：PtypFloatingTime；别名：PT_APPTIME；日期信息通过整数递增表示，起始于 1899 年 12 月 30 日午夜（时间零点）。时间信息通过自前一次午夜起的天数小数部分表示。例如，1900 年 1 月 4 日上午 6:00 将表示为数值 5.25（即自 1899 年 12 月 30 日起 5 又 1/4 天）。 |
| ErrorCode | 4 字节；一个 32 位整数，用于编码错误信息 规范名称: PtypErrorCode; 别名: PT_ERROR; |
| Boolean | 1 字节；限制为 1 或 0 规范名称: PtypBoolean; 别名: PT_BOOLEAN. bool; |
| Integer64 | 8 字节；一个 64 位整数 规范名称: PtypInteger64; 别名: PT_LONGLONG, PT_I8, i8, ui8; |
| 字符串 | 可变大小；一个 Unicode 字符串，采用 UTF-16LE 格式编码，带终止空字符 (0x0000)。规范名称: PtypString; 别名: PT_UNICODE, string; |
| String8 | 可变大小；一个多字节字符字符串，使用外部指定的编码，带终止空字符（单个 0 字节）。规范名称: PtypString8; 别名: PT_STRING8; |
| Time | 8 字节；一个 64 位整数，表示自 1601 年 1 月 1 日起的 100 纳秒间隔数 规范名称: PtypTime; 别名: PT_SYSTIME, time, datetime, datetime.tz, datetime.rfc1123, Date, time, time.tz; |
| Guid | 16 字节；一个 GUID，Data1、Data2 和 Data3 字段采用小端格式 规范名称: PtypGuid; 别名: PT_CLSID, UUID; |
| ServerId | 可变大小；一个 16 位 COUNT 字段，后跟一个结构体 规范名称: PtypServerId; 别名: PT_SVREID; |
| Restriction | 可变大小；一个字节数组，表示一个或多个 Restriction 结构体 规范名称: PtypRestriction; 别名: PT_SRESTRICT; |
| RuleAction | 可变大小；一个 16 位 COUNT 字段，后跟相应数量的 rule action 结构体 规范名称: PtypRuleAction; 别名: PT_ACTIONS; |
| Binary | 可变大小；一个 COUNT 字段，后跟相应数量的字节。规范名称: PtypBinary; 别名: PT_BINARY; |
| MultipleInteger16 | 可变大小；一个 COUNT 字段，后跟相应数量的 PtypInteger16 值。规范名称: PtypMultipleInteger16; 别名: PT_MV_SHORT, PT_MV_I2, mv.i2; |
| MultipleInteger32 | 可变大小；一个 COUNT 字段，后跟相应数量的 PtypInteger32 值。规范名称: PtypMultipleInteger32; 别名: PT_MV_LONG, PT_MV_I4, mv.i4; |
| MultipleFloating32 | 可变大小; 一个 COUNT 字段后跟该数量的 PtypFloating32 值。规范名称: PtypMultipleFloating32; 别名: PT_MV_FLOAT, PT_MV_R4, mv.float; |
| MultipleFloating64 | 可变大小; 一个 COUNT 字段后跟该数量的 PtypFloating64 值。规范名称: PtypMultipleFloating64; 别名: PT_MV_DOUBLE, PT_MV_R8; |
| MultipleCurrency | 可变大小; 一个 COUNT 字段后跟该数量的 PtypCurrency 值。规范名称: PtypMultipleCurrency; 别名: PT_MV_CURRENCY, mv.fixed.14.4; |
| MultipleFloatingTime | 可变大小; 一个 COUNT 字段后跟该数量的 PtypFloatingTime 值。规范名称: PtypMultipleFloatingTime; 别名: PT_MV_APPTIME; |
| MultipleBoolean | 可变大小; 一个 COUNT 字段后跟该数量的 PtypBoolean 值。规范名称: PtypMultipleBoolean; 别名: PT_MV_BOOLEAN; |
| MultipleInteger64 | 可变大小; 一个 COUNT 字段后跟该数量的 PtypInteger64 值。规范名称: PtypMultipleInteger64; 别名: PT_MV_I8, PT_MV_LONGLONG; |
| MultipleString | 可变大小; 一个 COUNT 字段后跟该数量的 PtypString 值。规范名称: PtypMultipleString; 别名: PT_MV_UNICODE; |
| MultipleString8 | 可变大小; 一个 COUNT 字段后跟该数量的 PtypString8 值。规范名称: PtypMultipleString8; 别名: PT_MV_STRING8, mv.string; |
| MultipleTime | 可变大小; 一个 COUNT 字段后跟该数量的 PtypTime 值。规范名称: PtypMultipleTime; 别名: PT_MV_SYSTIME; |
| MultipleGuid | 可变大小; 一个 COUNT 字段后跟该数量的 PtypGuid 值。规范名称: PtypMultipleGuid; 别名: PT_MV_CLSID, mv.uuid; |
| MultipleBinary | 可变大小; 一个 COUNT 字段后跟该数量的 PtypBinary 值。规范名称: PtypMultipleBinary; 别名: PT_MV_BINARY, mv.bin.hex; |
| Object | 该属性值是一个组件对象模型 (COM) 对象。规范名称: PtypObject 或 PtypEmbeddedTable; 别名: PT_OBJECT; |

