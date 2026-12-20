---
title: "EmailValidator.Validate"
second_title: "Aspose.Email 的 .NET API 参考"
description: "EmailValidator 方法。验证电子邮件地址"
type: docs
weight: 70
url: /zh/net/aspose.email.tools.verifications/emailvalidator/validate/
---
## Validate(string, ValidationPolicy, out ValidationResult) {#validate}

正在验证电子邮件地址

```csharp
public void Validate(string mailAddress, ValidationPolicy policy, out ValidationResult result)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailAddress | 字符串 | 要验证的邮件地址。 |
| policy | ValidationPolicy | 验证过程的策略。 |
| result | ValidationResult& | 验证过程的结果。 |

### 另请参见

* enum [ValidationPolicy](../../validationpolicy/)
* class [ValidationResult](../../validationresult/)
* class [EmailValidator](../)
* namespace [Aspose.Email.Tools.Verifications](../../emailvalidator/)
* assembly [Aspose.Email](../../../)

---

## Validate(string, out ValidationResult) {#validate_1}

使用 MailServer 验证策略验证电子邮件地址。

```csharp
public void Validate(string mailAddress, out ValidationResult result)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailAddress | 字符串 | 要验证的电子邮件地址。 |
| result | ValidationResult& | 验证的结果。 |

### 另请参见

* class [ValidationResult](../../validationresult/)
* class [EmailValidator](../)
* namespace [Aspose.Email.Tools.Verifications](../../emailvalidator/)
* assembly [Aspose.Email](../../../)


