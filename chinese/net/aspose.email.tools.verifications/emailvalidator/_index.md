---
title: "类 EmailValidator"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Tools.Verifications.EmailValidator 类。EmailValidator 类提供验证电子邮件地址的功能。"
type: docs
weight: 19960
url: /zh/net/aspose.email.tools.verifications/emailvalidator/
---
## EmailValidator class

EmailValidator 类提供验证电子邮件地址的功能。

```csharp
public sealed class EmailValidator
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [EmailValidator](emailvalidator/)() | 创建 EmailValidator 的实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [DnsServers](../../aspose.email.tools.verifications/emailvalidator/dnsservers/) { get; set; } | 获取或设置用于电子邮件验证的 DNS 服务器列表。 |
| [Timeout](../../aspose.email.tools.verifications/emailvalidator/timeout/) { get; set; } | 获取或设置请求超时前的时间长度（以毫秒为单位）。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Validate](../../aspose.email.tools.verifications/emailvalidator/validate/#validate_1)(string, out ValidationResult) | 使用 MailServer 验证策略验证电子邮件地址。 |
| [Validate](../../aspose.email.tools.verifications/emailvalidator/validate/#validate)(string, ValidationPolicy, out ValidationResult) | 正在验证电子邮件地址 |

## 事件

| 名称 | 描述 |
| --- | --- |
| event [DomainValidating](../../aspose.email.tools.verifications/emailvalidator/domainvalidating/) | 当验证电子邮件地址的域时发生此事件。 |
| event [MailServerValidating](../../aspose.email.tools.verifications/emailvalidator/mailservervalidating/) | 当在其邮件服务器上验证电子邮件地址时发生此事件。 |
| event [SyntaxValidating](../../aspose.email.tools.verifications/emailvalidator/syntaxvalidating/) | 当验证电子邮件地址的语法时发生此事件。 |

### 另请参见

* namespace [Aspose.Email.Tools.Verifications](../../aspose.email.tools.verifications/)
* assembly [Aspose.Email](../../)


