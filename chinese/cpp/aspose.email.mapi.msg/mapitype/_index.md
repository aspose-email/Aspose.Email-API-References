---
title: "MapiType 枚举"
linktitle: "MapiType"
articleTitle: "MapiType"
second_title: "Aspose.Email for C++"
description: "包含可与消息对象一起存储的可能的 MAPI 属性类型。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi.msg/mapitype/
---

## MapiType enumeration (28 values)

包含可与消息对象一起存储的可能的 MAPI 属性类型。

| 值 | 描述 |
| --- | --- |
| 无 | 未设置任何值。 |
| PT_SHORT | 2 字节，16 位整数 |
| PT_LONG | 4 字节，32 位整数 |
| PT_FLOAT | 4 字节，32 位浮点数 |
| PT_DOUBLE | 8 字节，64 位浮点数 |
| PT_CURRENCY | 8 字节，64 位有符号、缩放整数，表示十进制货币值，小数点右侧保留 4 位 |
| PT_APPTIME | 8 字节，64 位浮点数，其中整数部分表示自 1899 年 12 月 30 日起的天数，小数部分表示自午夜起的天数的分数 |
| PT_ERROR | 4 字节，32 位整数，编码错误信息 |
| PT_BOOLEAN | 1 字节，仅限于 1 或 0 |
| PT_OBJECT | 属性值是 COM 对象 |
| PT_LONGLONG | 8 字节，64 位整数 |
| PT_UNICODE | 可变大小，UTF-16LE 编码的 Unicode 字符串，带终止空字符 (0x0000) |
| PT_STRING8 | 可变大小，外部指定编码的多字节字符字符串，带终止空字符（单个 0 字节）。 |
| PT_SYSTIME | 8 字节，表示自 1601 年 1 月 1 日起的 100 纳秒间隔数的 64 位整数 |
| PT_CLSID | 16 字节，GUID，Data1、Data2 和 Data3 字段采用小端格式 |
| PT_BINARY | 可变大小，字节数组 |
| PT_MV_SHORT | 可变大小，PT_SHORT 值的集合。 |
| PT_MV_LONG | 可变大小，PT_LONG 值的集合。 |
| PT_MV_FLOAT | 可变大小，PT_FLOAT 值的集合。 |
| PT_MV_DOUBLE | 可变大小，PT_DOUBLE 值的集合。 |
| PT_MV_CURRENCY | 可变大小，PT_CURRENCY 值的集合。 |
| PT_MV_APPTIME | 可变大小，PT_APPTIME 值的集合。 |
| PT_MV_LONGLONG | 可变大小，PT_LONGLONG 值的集合。 |
| PT_MV_UNICODE | 可变大小，PT_UNICODE 值的集合。 |
| PT_MV_STRING8 | 可变大小，PT_STRING8 值的集合。 |
| PT_MV_SYSTIME | 可变大小，一组 PT_SYSTIME 值。 |
| PT_MV_CLSID | 可变大小，一组 PT_CLSID 值。 |
| PT_MV_BINARY | 可变大小，一组 PT_BINARY 值。 |

