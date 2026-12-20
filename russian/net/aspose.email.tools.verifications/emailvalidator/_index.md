---
title: "Класс EmailValidator"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Tools.Verifications.EmailValidator класс. Класс EmailValidator предоставляет возможность проверять адреса электронной почты."
type: docs
weight: 19960
url: /ru/net/aspose.email.tools.verifications/emailvalidator/
---
## EmailValidator class

Класс EmailValidator предоставляет возможность проверять адреса электронной почты.

```csharp
public sealed class EmailValidator
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [EmailValidator](emailvalidator/)() | Создайте экземпляр EmailValidator. |

## Свойства

| Имя | Описание |
| --- | --- |
| [DnsServers](../../aspose.email.tools.verifications/emailvalidator/dnsservers/) { get; set; } | Получает или задает список DNS‑серверов, используемых при проверке электронной почты. |
| [Timeout](../../aspose.email.tools.verifications/emailvalidator/timeout/) { get; set; } | Получает или задает длительность (в миллисекундах) до истечения времени ожидания запроса. |

## Методы

| Имя | Описание |
| --- | --- |
| [Validate](../../aspose.email.tools.verifications/emailvalidator/validate/#validate_1)(string, out ValidationResult) | Проверьте адрес электронной почты с политикой проверки MailServer. |
| [Validate](../../aspose.email.tools.verifications/emailvalidator/validate/#validate)(string, ValidationPolicy, out ValidationResult) | Проверка адреса электронной почты |

## События

| Имя | Описание |
| --- | --- |
| event [DomainValidating](../../aspose.email.tools.verifications/emailvalidator/domainvalidating/) | Это событие происходит при проверке домена адреса электронной почты. |
| event [MailServerValidating](../../aspose.email.tools.verifications/emailvalidator/mailservervalidating/) | Это событие происходит при проверке адреса электронной почты на его почтовом сервере. |
| event [SyntaxValidating](../../aspose.email.tools.verifications/emailvalidator/syntaxvalidating/) | Это событие происходит при проверке синтаксиса адреса электронной почты. |

### См. также

* namespace [Aspose.Email.Tools.Verifications](../../aspose.email.tools.verifications/)
* assembly [Aspose.Email](../../)


