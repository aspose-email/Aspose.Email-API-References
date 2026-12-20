---
title: "Класс JmapIdentityInfo"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Clients.Jmap.JmapIdentityInfo класс. Имя/электронная почта/ReplyTo отправляющей идентичности, используемое как From при отправке письма, аналогично настройке отображаемого имени MailAddress в SmtpClient от Aspose"
type: docs
weight: 15650
url: /ru/net/aspose.email.clients.jmap/jmapidentityinfo/
---
## JmapIdentityInfo class

Отправляющая идентификация (name/email/replyTo используется как From при отправке письма); аналогично настройке MailAddress + отображаемого имени в SmtpClient от Aspose.

```csharp
public class JmapIdentityInfo
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [JmapIdentityInfo](jmapidentityinfo/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Bcc](../../aspose.email.clients.jmap/jmapidentityinfo/bcc/) { get; } | Необязательный список адресов скрытой копии (BCC). |
| [Email](../../aspose.email.clients.jmap/jmapidentityinfo/email/) { get; } | Электронный адрес для идентичности. Обязательно. |
| [HtmlSignature](../../aspose.email.clients.jmap/jmapidentityinfo/htmlsignature/) { get; } | HTML‑подпись, добавляемая к исходящим сообщениям. По умолчанию пустая строка. |
| [Id](../../aspose.email.clients.jmap/jmapidentityinfo/id/) { get; } | Идентификатор, назначенный сервером. Опускается при построении полезной нагрузки создания. |
| [MayDelete](../../aspose.email.clients.jmap/jmapidentityinfo/maydelete/) { get; } | Указывает, может ли идентификатор быть удалён. Назначается сервером; опускается при построении полезной нагрузки создания. |
| [Name](../../aspose.email.clients.jmap/jmapidentityinfo/name/) { get; } | Отображаемое имя для идентификатора. По умолчанию — пустая строка. |
| [ReplyTo](../../aspose.email.clients.jmap/jmapidentityinfo/replyto/) { get; } | Необязательный список адресов для ответа. |
| [TextSignature](../../aspose.email.clients.jmap/jmapidentityinfo/textsignature/) { get; } | Текстовая подпись, добавляемая к исходящим сообщениям. По умолчанию — пустая строка. |

### См. также

* namespace [Aspose.Email.Clients.Jmap](../../aspose.email.clients.jmap/)
* assembly [Aspose.Email](../../)


