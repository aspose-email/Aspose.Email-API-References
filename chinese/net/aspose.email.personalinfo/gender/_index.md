---
title: "枚举 Gender"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.Gender 枚举。指定人的性别"
type: docs
weight: 18410
url: /zh/net/aspose.email.personalinfo/gender/
---
## Gender enumeration

指定一个人的性别。

```csharp
public enum Gender
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| Unspecified | `0` | 性别未定义。联系人的性别未指定或未知。 |
| Female | `1` | 女性性别。用于表示联系人认同为女性。 |
| Male | `2` | 男性性别。用于表示联系人认同为男性。 |

## 备注

使用[`Gender`](../contact/gender/)属性来指定或检索联系人的性别信息。此属性主要用于联系人的个性化和索引。

## 示例

[C#]

```csharp
var contact = new Contact();
contact.GivenName = "John";
contact.Surname = "Doe";
contact.Gender = Gender.Male;
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


