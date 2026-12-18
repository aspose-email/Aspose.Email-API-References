---
title: "FileAsMapping 枚举"
linktitle: "FileAsMapping"
articleTitle: "FileAsMapping"
second_title: "Aspose.Email for C++"
description: "指定当其他联系人名称属性更改时，如何生成和重新计算 dispidFileAs 属性的值。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.personalinfo/fileasmapping/
---

## FileAsMapping enumeration (20 values)

指定当其他联系人名称属性更改时，如何生成和重新计算 dispidFileAs 属性的值。符合 MS-OXPROPS 2014 年 7 月 31 日的第 16.2 版修订。

| 值 | 描述 |
| --- | --- |
| 空 | 空值。 |
| DisplayName | DisplayName |
| FirstName | GivenName |
| LastName | Surname |
| Organization | 公司名称 |
| 名中间名姓代 | 名 中间名 姓 代 |
| 姓名中间名 | 姓，名 中间名 |
| 姓名中间名2 | 姓名 中间名 |
| 姓名中间名3 | 姓 名 中间名 |
| 组织姓名中间名 | 公司名称\r\n姓，名 中间名 |
| 组织姓名中间名2 | 公司名称\r\n姓名 中间名 |
| 组织姓名中间名3 | 公司名称\r\n姓 名 中间名 |
| 姓名中间名组织 | 姓，名 中间名\r\n公司名称 |
| 姓名中间名组织2 | 姓名 中间名\r\n公司名称 |
| 姓名中间名组织3 | 姓 名 PidTagMiddleName\r\n公司名称 |
| 姓名中间名代 | 姓 名 中间名 代 |
| 姓名中间名代2 | 姓名 中间名 代 |
| BestMatch | 指定当显示联系人时，应用程序应尝试使用 dispidFileUnder 的当前值以及其他联系人属性，以在此表的先前值中为 dispidFileUnderId 找到一个 "最佳匹配"。 |
| AccordingToLocale | 指定当显示联系人时，应用程序应根据语言区域为 dispidFileUnderId 选择适当的默认值，并更新 dispidFileUnder 以匹配所选值。 |
| 无 | 指定 FileUnder 是用户提供的，在其他联系人名称属性更改时不应被修改。即 FileUnder 的值不是由其他属性构造的。 |

