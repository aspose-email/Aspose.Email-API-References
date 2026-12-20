---
title: "Класс InboxRule"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.Exchange.InboxRule. Представляет правило входящей почты"
type: docs
weight: 2110
url: /ru/net/aspose.email.clients.exchange/inboxrule/
---
## InboxRule class

Представляет правило входящей почты.

```csharp
public sealed class InboxRule
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [InboxRule](inboxrule/)() | Инициализирует новый экземпляр класса `InboxRule` |

## Свойства

| Имя | Описание |
| --- | --- |
| [Actions](../../aspose.email.clients.exchange/inboxrule/actions/) { get; set; } | Получает или задаёт действия, которые будут выполнены над сообщением, когда условия выполнены. |
| [Conditions](../../aspose.email.clients.exchange/inboxrule/conditions/) { get; set; } | Получает или задаёт условия, которые при выполнении активируют действия правила для данного правила. |
| [DisplayName](../../aspose.email.clients.exchange/inboxrule/displayname/) { get; set; } | Получает или задаёт отображаемое имя правила. |
| [Exceptions](../../aspose.email.clients.exchange/inboxrule/exceptions/) { get; set; } | Получает или задаёт исключения, представляющие все доступные условия исключений правила для правила входящей почты. |
| [IsEnabled](../../aspose.email.clients.exchange/inboxrule/isenabled/) { get; set; } | Получает или задаёт значение, указывающее, включено ли правило. |
| [IsInError](../../aspose.email.clients.exchange/inboxrule/isinerror/) { get; } | Получает значение, указывающее, находится ли правило в состоянии ошибки. |
| [IsNotSupported](../../aspose.email.clients.exchange/inboxrule/isnotsupported/) { get; } | Получает значение, указывающее, нельзя ли изменить правило с помощью управляемых API кода. |
| [IsReadOnly](../../aspose.email.clients.exchange/inboxrule/isreadonly/) { get; set; } | Получает или задаёт значение, указывающее, является ли правило только для чтения. |
| [Priority](../../aspose.email.clients.exchange/inboxrule/priority/) { get; set; } | Получает или задаёт значение, указывающее порядок выполнения правила. |
| [RuleId](../../aspose.email.clients.exchange/inboxrule/ruleid/) { get; set; } | Получает или задаёт идентификатор правила. |

## Методы

| Имя | Описание |
| --- | --- |
| static [CreateRuleDeleteContaining](../../aspose.email.clients.exchange/inboxrule/createruledeletecontaining/)(string[]) | Создаёт правило входящей почты, которое удаляет сообщения, содержащие указанные строки в теле или в теме. |
| static [CreateRuleDeleteFrom](../../aspose.email.clients.exchange/inboxrule/createruledeletefrom/)(MailAddress) | Создаёт правило входящей почты, которое удаляет сообщения от указанных отправителей. |
| static [CreateRuleMoveContaining](../../aspose.email.clients.exchange/inboxrule/createrulemovecontaining/)(string[], string) | Создаёт правило входящей почты, которое перемещает сообщения, содержащие указанные строки в теле или в теме, в указанный каталог. |
| static [CreateRuleMoveFrom](../../aspose.email.clients.exchange/inboxrule/createrulemovefrom/)(MailAddress, string) | Создаёт правило входящей почты, которое перемещает сообщения от указанных отправителей в указанный каталог. |

### См. также

* namespace [Aspose.Email.Clients.Exchange](../../aspose.email.clients.exchange/)
* assembly [Aspose.Email](../../)


