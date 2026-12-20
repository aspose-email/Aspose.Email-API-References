---
title: "枚举 MapiType"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.Msg.MapiType 枚举。包含可与消息对象一起存储的可能 MAPI 属性类型"
type: docs
weight: 17780
url: /zh/net/aspose.email.mapi.msg/mapitype/
---
## MapiType enumeration

包含可与消息对象一起存储的可能的 MAPI 属性类型。

```csharp
public enum MapiType
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 未设置任何值。 |
| PT_SHORT | `2` | 2 字节，16 位整数 |
| PT_LONG | `3` | 4 字节，32 位整数 |
| PT_FLOAT | `4` | 4 字节，32 位浮点数 |
| PT_DOUBLE | `5` | 8 字节，64 位浮点数 |
| PT_CURRENCY | `6` | 8 字节，64 位有符号、缩放整数，表示十进制货币值，小数点右侧保留 4 位 |
| PT_APPTIME | `7` | 8 字节，64 位浮点数，其中整数部分表示自 1899 年 12 月 30 日起的天数，小数部分表示自午夜起的天数小数 |
| PT_ERROR | `10` | 4 字节，32 位整数，用于编码错误信息 |
| PT_BOOLEAN | `11` | 1 字节，仅限于 1 或 0 |
| PT_OBJECT | `13` | 属性值是 COM 对象 |
| PT_LONGLONG | `20` | 8 字节，64 位整数 |
| PT_UNICODE | `31` | 可变大小，UTF-16LE 编码的 Unicode 字符串，带终止空字符 (0x0000) |
| PT_STRING8 | `30` | 可变大小，外部指定编码的多字节字符字符串，带终止空字符（单个 0 字节）。 |
| PT_SYSTIME | `64` | 8 字节，表示自 1601 年 1 月 1 日起的 100 纳秒间隔数的 64 位整数 |
| PT_CLSID | `72` | 16 字节，GUID，Data1、Data2 和 Data3 字段采用小端格式 |
| PT_BINARY | `258` | 可变大小，字节数组 |
| PT_MV_SHORT | `4098` | 可变大小，一组 PT_SHORT 值。 |
| PT_MV_LONG | `4099` | 可变大小，一组 PT_LONG 值。 |
| PT_MV_FLOAT | `4100` | 可变大小，一组 PT_FLOAT 值。 |
| PT_MV_DOUBLE | `4101` | 可变大小，一组 PT_DOUBLE 值。 |
| PT_MV_CURRENCY | `4102` | 可变大小，一组 PT_CURRENCY 值。 |
| PT_MV_APPTIME | `4103` | 可变大小，一组 PT_APPTIME 值。 |
| PT_MV_LONGLONG | `4116` | 可变大小，一组 PT_LONGLONG 值。 |
| PT_MV_UNICODE | `4127` | 可变大小，一组 PT_UNICODE 值。 |
| PT_MV_STRING8 | `4126` | 可变大小，一组 PT_STRING8 值。 |
| PT_MV_SYSTIME | `4160` | 可变大小，一组 PT_SYSTIME 值。 |
| PT_MV_CLSID | `4168` | 可变大小，一组 PT_CLSID 值。 |
| PT_MV_BINARY | `4354` | 可变大小，一组 PT_BINARY 值。 |

### 另请参见

* namespace [Aspose.Email.Mapi.Msg](../../aspose.email.mapi.msg/)
* assembly [Aspose.Email](../../)


