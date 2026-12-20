---
title: "MapiRecipient.EmailAddress"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiRecipient 属性。获取或设置收件人的 SMTP 形式的电子邮件地址"
type: docs
weight: 40
url: /zh/net/aspose.email.mapi/mapirecipient/emailaddress/
---
## MapiRecipient.EmailAddress property

获取或设置收件人的电子邮件地址（SMTP 形式）。

```csharp
public string EmailAddress { get; set; }
```

### Property Value

电子邮件地址。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 该值为 `null` 或为空。 |
| ArgumentException | 地址无效。 |

## 备注

对于 Exchange (`EX`) 收件人，将返回 SMTP 地址，取自 `PR_SMTP_ADDRESS`。设置地址还会更新收件人的搜索键和 EntryID。

### 另请参见

* class [MapiRecipient](../)
* namespace [Aspose.Email.Mapi](../../mapirecipient/)
* assembly [Aspose.Email](../../../)


