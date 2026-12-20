---
title: "枚举 ContactFieldsSet"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.ContactFieldsSet 枚举。定义将联系人保存为 MHTML 时写入的联系人字段组。可以组合这些值。"
type: docs
weight: 16100
url: /zh/net/aspose.email/contactfieldsset/
---
## ContactFieldsSet enumeration

定义将联系人保存为 MHTML 时写入的联系字段组。可以组合这些值。

```csharp
[Flags]
public enum ContactFieldsSet
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 无字段；仅写入联系人的备注。 |
| NameInfo | `1` | 名称字段。 |
| PersonalInfo | `2` | 个人信息字段。 |
| ProfessionalInfo | `4` | 职业信息字段。 |
| PhysicalAddresses | `8` | 邮政地址。 |
| Telephones | `10` | 电话号码。 |
| ElectronicAddresses | `20` | 电子邮件地址和传真号码。 |
| Events | `40` | 日期，例如生日。 |
| OtherFields | `80` | 其他字段。 |
| AllExisting | `100` | 所有具有值的字段。 |

### 另请参见

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


