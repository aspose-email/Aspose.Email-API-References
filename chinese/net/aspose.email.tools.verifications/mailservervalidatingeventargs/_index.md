---
title: "类 MailServerValidatingEventArgs"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Tools.Verifications.MailServerValidatingEventArgs 类。提供 MailServerValidatingEvent 事件的数据。"
type: docs
weight: 19970
url: /zh/net/aspose.email.tools.verifications/mailservervalidatingeventargs/
---
## MailServerValidatingEventArgs class

提供 MailServerValidatingEvent 事件的数据。

```csharp
public class MailServerValidatingEventArgs : DomainValidatingEventArgs
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MailServerValidatingEventArgs](mailservervalidatingeventargs/)(string, MailAddress, string[]) | 初始化 SyntaxValidatingEventArgs 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Domain](../../aspose.email.tools.verifications/domainvalidatingeventargs/domain/) { get; } | 获取域。 |
| [Mail](../../aspose.email.tools.verifications/syntaxvalidatingeventargs/mail/) { get; } | 获取正在验证的邮件地址。 |
| [MailAddress](../../aspose.email.tools.verifications/domainvalidatingeventargs/mailaddress/) { get; } | 获取邮件地址。 |
| [MailExchangeServers](../../aspose.email.tools.verifications/mailservervalidatingeventargs/mailexchangeservers/) { get; } | 获取邮件交换服务器列表。 |
| [Result](../../aspose.email.tools.verifications/syntaxvalidatingeventargs/result/) { get; set; } | 获取或设置验证结果。 |
| [Skip](../../aspose.email.tools.verifications/syntaxvalidatingeventargs/skip/) { get; set; } | 指示是否忽略检查。 |

### 另请参见

* class [DomainValidatingEventArgs](../domainvalidatingeventargs/)
* namespace [Aspose.Email.Tools.Verifications](../../aspose.email.tools.verifications/)
* assembly [Aspose.Email](../../)


