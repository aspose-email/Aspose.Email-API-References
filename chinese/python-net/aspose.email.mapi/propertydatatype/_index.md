---
title: "PropertyDataType"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 1300
url: /zh/python-net/aspose.email.mapi/propertydatatype/
---

## PropertyDataType enumeration

[MS-OXCDATA]: Data Structures

## Members
| 成员名称 | 描述 |
| :- | :- |
| UNSPECIFIED | Any：此属性类型值匹配任何类型；<br/>            服务器必须在响应中返回实际类型。<br/>            服务器不得在除 NspiGetIDsFromNames 之外的客户端请求中返回此类型<br/>            或 RopGetPropertyIdsFromNames ROP 请求（[MS-OXCROPS] 第 2.2.8.1 节）。<br/>            规范名称：PtypUnspecified；别名：PT_UNSPECIFIED; |
| NULL | None：此属性是占位符。 <br/>            规范名称：PtypNull；别名：PT_NULL; |
| INTEGER16 | 2 字节；一个 16 位整数 <br/>            规范名称：PtypInteger16；别名：PT_SHORT, PT_I2, i2, ui2; |
| INTEGER32 | 4 字节；一个 32 位整数 <br/>            规范名称：PtypInteger32；别名：PT_LONG, PT_I4, int, ui4; |
| FLOATING32 | 4 字节；一个 32 位浮点数<br/>            Specification name: PtypFloating32; Alternate names: PT_FLOAT, PT_R4, float, r4; |
| FLOATING64 | 8 字节；一个 64 位浮点数 <br/>            Specification name: PtypFloating64; Alternate names: PT_DOUBLE, PT_R8, r8; |
| CURRENCY | 8 字节；一个 64 位有符号，<br/>            以缩放整数表示的十进制货币值，<br/>            小数点右侧保留四位<br/>            Specification name: PtypCurrency; Alternate names: PT_CURRENCY, fixed.14.4; |
| FLOATING_TIME | 8 字节；一个 64 位浮点数，其中整数部分表示自 1899 年 12 月 30 日起的天数，<br/>            小数部分表示自午夜起的天数小数<br/>            Specification name: PtypFloatingTime; Alternate names: PT_APPTIME;<br/>            日期信息通过整数递增表示，起始时间为 1899 年 12 月 30 日午夜（时间零点）。<br/>            时间信息通过自前一午夜起的天数小数表示。<br/>            例如，1900 年 1 月 4 日上午 6:00 将表示为 5.25（即自 1899 年 12 月 30 日起的 5 又四分之一天）。 |
| ERROR_CODE | 4 字节；一个 32 位整数，用于编码错误信息 <br/>            Specification name: PtypErrorCode; Alternate names: PT_ERROR; |
| BOOLEAN | 1 字节；限制为 1 或 0 <br/>            Specification name: PtypBoolean; Alternate names: PT_BOOLEAN. bool; |
| INTEGER64 | 8 字节；一个 64 位整数  <br/>            Specification name: PtypInteger64; Alternate names: PT_LONGLONG, PT_I8, i8, ui8; |
| STRING | 可变大小；一个使用 UTF-16LE 编码的 Unicode 字符串，带有终止空字符 (0x0000)。<br/>            Specification name: PtypString; Alternate names: PT_UNICODE, string; |
| STRING8 | 可变大小；一个使用外部指定编码的多字节字符字符串，带有终止空字符（单个 0 字节）。<br/>            Specification name: PtypString8; Alternate names: PT_STRING8; |
| TIME | 8 字节；一个 64 位整数，表示自 1601 年 1 月 1 日起的 100 纳秒间隔数 <br/>            Specification name: PtypTime; Alternate names: PT_SYSTIME, time, datetime, datetime.tz, datetime.rfc1123, Date, time, time.tz; |
| GUID | 16 字节；一个 GUID，其 Data1、Data2 和 Data3 字段采用小端格式 <br/>            Specification name: PtypGuid; Alternate names: PT_CLSID, UUID; |
| SERVER_ID | 可变大小；一个 16 位 COUNT 字段，后跟一个结构体 <br/>            Specification name: PtypServerId; Alternate names: PT_SVREID; |
| RESTRICTION | 可变大小；一个字节数组，表示一个或多个 Restriction 结构 <br/>            Specification name: PtypRestriction; Alternate names: PT_SRESTRICT; |
| RULE_ACTION | 可变大小；一个 16 位 COUNT 字段，后跟相应数量的规则动作结构 <br/>            Specification name: PtypRuleAction; Alternate names: PT_ACTIONS; |
| BINARY | 可变大小；一个 COUNT 字段，后跟相应数量的字节。 <br/>            Specification name: PtypBinary; Alternate names: PT_BINARY; |
| MULTIPLE_INTEGER16 | 可变大小；一个 COUNT 字段后跟该数量的 PtypInteger16 值。 <br/>            规范名称: PtypMultipleInteger16; 替代名称: PT_MV_SHORT, PT_MV_I2, mv.i2; |
| MULTIPLE_INTEGER32 | 可变大小；一个 COUNT 字段后跟该数量的 PtypInteger32 值。 <br/>            规范名称: PtypMultipleInteger32; 替代名称: PT_MV_LONG, PT_MV_I4, mv.i4; |
| MULTIPLE_FLOATING32 | 可变大小；一个 COUNT 字段后跟该数量的 PtypFloating32 值。 <br/>            规范名称: PtypMultipleFloating32; 替代名称: PT_MV_FLOAT, PT_MV_R4, mv.float; |
| MULTIPLE_FLOATING64 | 可变大小；一个 COUNT 字段后跟该数量的 PtypFloating64 值。 <br/>            规范名称: PtypMultipleFloating64; 替代名称: PT_MV_DOUBLE, PT_MV_R8; |
| MULTIPLE_CURRENCY | 可变大小；一个 COUNT 字段后跟该数量的 PtypCurrency 值。 <br/>            规范名称: PtypMultipleCurrency; 替代名称: PT_MV_CURRENCY, mv.fixed.14.4; |
| MULTIPLE_FLOATING_TIME | 可变大小；一个 COUNT 字段后跟该数量的 PtypFloatingTime 值。 <br/>            规范名称: PtypMultipleFloatingTime; 替代名称: PT_MV_APPTIME; |
| MULTIPLE_BOOLEAN | 可变大小；一个 COUNT 字段后跟该数量的 PtypBoolean 值。 <br/>            规范名称: PtypMultipleBoolean; 替代名称: PT_MV_BOOLEAN; |
| MULTIPLE_INTEGER64 | 可变大小；一个 COUNT 字段后跟该数量的 PtypInteger64 值。 <br/>            规范名称: PtypMultipleInteger64; 替代名称: PT_MV_I8, PT_MV_LONGLONG; |
| MULTIPLE_STRING | 可变大小；一个 COUNT 字段后跟该数量的 PtypString 值。 <br/>            规范名称: PtypMultipleString; 替代名称: PT_MV_UNICODE; |
| MULTIPLE_STRING8 | 可变大小；一个 COUNT 字段后跟该数量的 PtypString8 值。 <br/>            规范名称: PtypMultipleString8; 替代名称: PT_MV_STRING8, mv.string; |
| MULTIPLE_TIME | 可变大小；一个 COUNT 字段后跟该数量的 PtypTime 值。 <br/>            规范名称: PtypMultipleTime; 替代名称: PT_MV_SYSTIME; |
| MULTIPLE_GUID | 可变大小；一个 COUNT 字段后跟该数量的 PtypGuid 值。 <br/>            规范名称: PtypMultipleGuid; 替代名称: PT_MV_CLSID, mv.uuid; |
| MULTIPLE_BINARY | 可变大小；一个 COUNT 字段后跟该数量的 PtypBinary 值。 <br/>            规范名称：PtypMultipleBinary；别名：PT_MV_BINARY，mv.bin.hex； |
| OBJECT | 属性值是一个组件对象模型 (COM) 对象。 <br/>            规范名称：PtypObject 或 PtypEmbeddedTable；别名：PT_OBJECT； |

### 另请参阅

* namespace [aspose.email.mapi](/email/python-net/aspose.email.mapi/)
* assembly [Aspose.Email](/email/python-net/)

