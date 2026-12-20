---
title: "类 InboxRule"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Exchange.InboxRule 类。表示收件箱规则。"
type: docs
weight: 2110
url: /zh/net/aspose.email.clients.exchange/inboxrule/
---
## InboxRule class

表示一个收件箱规则。

```csharp
public sealed class InboxRule
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [InboxRule](inboxrule/)() | 初始化 `InboxRule` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Actions](../../aspose.email.clients.exchange/inboxrule/actions/) { get; set; } | 获取或设置在条件满足时对消息采取的操作。 |
| [Conditions](../../aspose.email.clients.exchange/inboxrule/conditions/) { get; set; } | 获取或设置在满足时将触发该规则操作的条件。 |
| [DisplayName](../../aspose.email.clients.exchange/inboxrule/displayname/) { get; set; } | 获取或设置规则的显示名称。 |
| [Exceptions](../../aspose.email.clients.exchange/inboxrule/exceptions/) { get; set; } | 获取或设置表示收件箱规则的所有可用规则例外条件的异常。 |
| [IsEnabled](../../aspose.email.clients.exchange/inboxrule/isenabled/) { get; set; } | 获取或设置指示规则是否已启用的值。 |
| [IsInError](../../aspose.email.clients.exchange/inboxrule/isinerror/) { get; } | 获取指示规则是否处于错误状态的值。 |
| [IsNotSupported](../../aspose.email.clients.exchange/inboxrule/isnotsupported/) { get; } | 获取指示规则是否无法通过托管代码 API 修改的值。 |
| [IsReadOnly](../../aspose.email.clients.exchange/inboxrule/isreadonly/) { get; set; } | 获取或设置指示规则是否为只读的值。 |
| [Priority](../../aspose.email.clients.exchange/inboxrule/priority/) { get; set; } | 获取或设置指示规则执行顺序的值。 |
| [RuleId](../../aspose.email.clients.exchange/inboxrule/ruleid/) { get; set; } | 获取或设置规则标识符。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [CreateRuleDeleteContaining](../../aspose.email.clients.exchange/inboxrule/createruledeletecontaining/)(string[]) | 创建收件箱规则，删除正文或主题中包含指定字符串的邮件。 |
| static [CreateRuleDeleteFrom](../../aspose.email.clients.exchange/inboxrule/createruledeletefrom/)(MailAddress) | 创建收件箱规则，删除来自指定发件人的邮件。 |
| static [CreateRuleMoveContaining](../../aspose.email.clients.exchange/inboxrule/createrulemovecontaining/)(string[], string) | 创建收件箱规则，将正文或主题中包含指定字符串的邮件移动到指定文件夹。 |
| static [CreateRuleMoveFrom](../../aspose.email.clients.exchange/inboxrule/createrulemovefrom/)(MailAddress, string) | 创建收件箱规则，将来自指定发件人的邮件移动到指定文件夹。 |

### 另请参见

* namespace [Aspose.Email.Clients.Exchange](../../aspose.email.clients.exchange/)
* assembly [Aspose.Email](../../)


