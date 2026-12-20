---
title: "枚举 FileAsMapping"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.FileAsMapping 枚举。指定在其他联系人名称属性更改时如何生成和重新计算 FileAs 属性的值。"
type: docs
weight: 18400
url: /zh/net/aspose.email.personalinfo/fileasmapping/
---
## FileAsMapping enumeration

指定当其他联系人名称属性更改时，如何生成和重新计算 FileAs 属性的值。

```csharp
public enum FileAsMapping : long
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| Empty | `0` | 空值。不应用 file-as 映射。 |
| DisplayName | `12289` | DisplayName。使用联系人的显示名称作为 file-as 值。 |
| FirstName | `14854` | GivenName。使用名字作为 file-as 值。 |
| LastName | `14865` | Surname。使用姓氏作为 file-as 值。 |
| Organization | `14870` | CompanyName。使用组织或公司名称作为 file-as 值。 |
| FirstMiddleLastGen | `14854` | GivenName MiddleName Surname 生成方式。按名字、其中间名和后缀进行归档。 |
| LastFirstMiddle | `32791` | Surname, GivenName MiddleName。按姓氏、名字和中间名进行归档。 |
| LastFirstMiddle2 | `32816` | SurnameGivenName MiddleName。按姓氏和名字（无逗号）以及中间名进行归档。 |
| LastFirstMiddle3 | `32817` | Surname GivenName MiddleName。按姓氏、名字（空格分隔）以及中间名进行归档。 |
| OrgLastFirstMiddle | `32792` | CompanyName\r\nSurname, GivenName MiddleName。先按公司名称，然后按姓名归档。 |
| OrgLastFirstMiddle2 | `32818` | CompanyName\r\nSurnameGivenName MiddleName。先按公司名称，然后按无逗号的姓氏归档。 |
| OrgLastFirstMiddle3 | `32819` | CompanyName\r\nSurname GivenName MiddleName。先按公司名称，然后按带空格的姓氏归档。 |
| LastFirstMiddleOrg | `32793` | Surname, GivenName MiddleName\r\nCompanyName。先按姓名，然后按公司名称归档。 |
| LastFirstMiddleOrg2 | `32820` | SurnameGivenName MiddleName\r\nCompanyName。先按无逗号的姓氏，然后按公司归档。 |
| LastFirstMiddleOrg3 | `32821` | Surname GivenName PidTagMiddleName\r\nCompanyName。先按带空格的姓氏，然后按公司归档。 |
| LastFirstMiddleGen | `32822` | Surname GivenName MiddleName 生成方式。按完整姓名和后缀归档在姓氏下。 |
| LastFirstMiddleGen2 | `32824` | SurnameGivenName MiddleName 生成方式。按无逗号的姓氏、完整姓名和后缀归档。 |
| BestMatch | `4294967293` | 指定，当显示联系人时，应用程序应尝试使用 dispidFileUnder 的当前值以及其他联系人属性，以找到 dispidFileUnderId 的“最佳匹配”。 |
| AccordingToLocale | `4294967294` | 指定，当显示联系人时，应用程序应为 dispidFileUnderId 选择适当的默认值（根据语言区域），并更新 dispidFileUnder 以匹配所选值。 |
| None | `4294967295` | 指定 FileUnder 由用户提供，在其他联系人名称属性更改时不应被修改。即 FileUnder 的值并非由其他属性构建。 |

## 备注

此枚举定义了基于其他联系人名称属性生成 `FileAs` 属性值的映射规则。`FileAs` 属性被联系人管理应用程序用于确定联系人如何排序和显示。

这些值对应于 2014 年 7 月 31 日的 MS-OXPROPS 第 16.2 版，并包含姓名、姓氏、公司名称以及代数后缀的各种组合。

使用 [`FileAsMapping`](../contact/fileasmapping/) 来指定自动生成 FileAs 值的规则。

## 示例

[C#]

```csharp
var contact = new Contact();
contact.GivenName = "John";
contact.Surname = "Doe";
contact.CompanyName = "Contoso Ltd";

// 基于公司名称，然后是姓名，自动生成 FileAs
contact.FileAsMapping = FileAsMapping.OrgLastFirstMiddle;

// FileAs 将为："Contoso Ltd\nDoe, John"
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


