---
title: "FileAsMapping"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 470
url: /zh/python-net/aspose.email.personalinfo/fileasmapping/
---

## FileAsMapping enumeration

指定在其他联系人名称属性更改时，如何生成和重新计算 dispidFileAs 属性的值。<br/>            与 2014年7月31日的 MS-OXPROPS 修订版 16.2 相吻合

## Members
| 成员名称 | 描述 |
| :- | :- |
| EMPTY | 空值。 |
| 显示名称 | DisplayName |
| FIRST_NAME | GivenName |
| LAST_NAME | Surname |
| ORGANIZATION | CompanyName |
| FIRST_MIDDLE_LAST_GEN | GivenName MiddleName Surname 代 |
| LAST_FIRST_MIDDLE | Surname, GivenName MiddleName |
| LAST_FIRST_MIDDLE2 | SurnameGivenName MiddleName |
| LAST_FIRST_MIDDLE3 | Surname GivenName MiddleName |
| ORG_LAST_FIRST_MIDDLE | CompanyName\r\nSurname, GivenName MiddleName |
| ORG_LAST_FIRST_MIDDLE2 | CompanyName\r\nSurnameGivenName MiddleName |
| ORG_LAST_FIRST_MIDDLE3 | CompanyName\r\nSurname GivenName MiddleName |
| LAST_FIRST_MIDDLE_ORG | 姓氏, 名字 中间名\r\n公司名称 |
| LAST_FIRST_MIDDLE_ORG2 | 姓名字 中间名\r\n公司名称 |
| LAST_FIRST_MIDDLE_ORG3 | 姓 名 PidTagMiddleName\r\n公司名称 |
| LAST_FIRST_MIDDLE_GEN | 姓 名 中间名 代 |
| LAST_FIRST_MIDDLE_GEN2 | 姓名字 中间名 代 |
| BEST_MATCH | 指定，当显示联系人时，<br/>            应用程序应尝试使用 dispidFileUnder 的当前值和其他联系人属性 <br/>            来为 dispidFileUnderId 在此表中的先前值中找到 \"最佳匹配\"。 |
| ACCORDING_TO_LOCALE | 指定，当显示联系人时，<br/>            应用程序应选择适当的默认值（根据语言区域）<br/>            用于 dispidFileUnderId 并更新 dispidFileUnder 以匹配该选择。 |
| 无 | 指定，FileUnder 是用户提供的，在其他联系人名称属性更改时不应被更改。<br/>            即 FileUnder 的值不是由其他属性构建的。 |

### 另请参阅

* namespace [aspose.email.personalinfo](/email/python-net/aspose.email.personalinfo/)
* assembly [Aspose.Email](/email/python-net/)

