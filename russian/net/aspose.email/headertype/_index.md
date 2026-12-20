---
title: "Класс HeaderType"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.HeaderType. Определяет стандартный заголовок интернет‑сообщения, такой как From, Subject или ContentType"
type: docs
weight: 16380
url: /ru/net/aspose.email/headertype/
---
## HeaderType class

Определяет стандартный заголовок интернет‑сообщения, такой как `From`, `Subject` или `Content-Type`.

```csharp
public sealed class HeaderType
```

## Свойства

| Имя | Описание |
| --- | --- |
| static [ApparentlyTo](../../aspose.email/headertype/apparentlyto/) { get; } | Получает заголовок `Apparently-To`: получателей, добавляемый некоторыми серверами, когда сообщение не содержит заголовка `To`. Нестандартный; может раскрыть получателей BCC. |
| static [ApprovedBy](../../aspose.email/headertype/approvedby/) { get; } | Получает заголовок `Approved-By`: модератора, одобрившего сообщение, размещённое в модерируемом рассылочном списке (RFC 1036). Нестандартный в электронной почте. |
| static [Bcc](../../aspose.email/headertype/bcc/) { get; } | Получает заголовок `Bcc`: получателей скрытой копии, которых остальные получатели не видят. Он удаляется перед доставкой сообщения. |
| static [CC](../../aspose.email/headertype/cc/) { get; } | Получает заголовок `Cc`: получателей копии, которых видят все получатели. |
| static [Comments](../../aspose.email/headertype/comments/) { get; } | Получает заголовок `Comments`: свободный текст о сообщении (RFC 2822). |
| static [ContentTransferEncoding](../../aspose.email/headertype/contenttransferencoding/) { get; } | Получает заголовок `Content-Transfer-Encoding`: способ кодирования тела для передачи, например `7bit`, `8bit`, `base64` или `quoted-printable` (RFC 2045). |
| static [ContentType](../../aspose.email/headertype/contenttype/) { get; } | Получает заголовок `Content-Type`: тип медиа содержимого и его параметры, например `text/plain; charset=\"utf-8\"` (RFC 2045). |
| static [Date](../../aspose.email/headertype/date/) { get; } | Получает заголовок `Date`: дату и время создания сообщения в виде `Tue, 9 Jan 2001 23:40:00 -0800`. Он берётся из часов компьютера отправителя. |
| static [DispositionNotificationTo](../../aspose.email/headertype/dispositionnotificationto/) { get; } | Получает заголовок `Disposition-Notification-To`: адрес, на который отправлять уведомление о прочтении (уведомление о состоянии сообщения). Клиент получателя может игнорировать запрос. |
| static [FollowupTo](../../aspose.email/headertype/followupto/) { get; } | Получает заголовок `Followup-To`: группы новостей, в которые должна быть направлена последующая дискуссия (RFC 1036). Не является стандартом в электронной почте. |
| static [From](../../aspose.email/headertype/from/) { get; } | Получает заголовок `From`: автора сообщения. |
| static [Importance](../../aspose.email/headertype/importance/) { get; } | Получает заголовок `Importance`: важность сообщения: low, normal или high. |
| static [InReplyTo](../../aspose.email/headertype/inreplyto/) { get; } | Получает заголовок `In-Reply-To`: `Message-ID` сообщения, на которое данное отвечает. |
| static [MessageID](../../aspose.email/headertype/messageid/) { get; } | Получает заголовок `Message-ID`: уникальный идентификатор сообщения (RFC 822, RFC 1036). |
| static [MIMEVersion](../../aspose.email/headertype/mimeversion/) { get; } | Получает заголовок `MIME-Version`: версию MIME, в которой отформатировано сообщение (RFC 2045). |
| static [Newsgroups](../../aspose.email/headertype/newsgroups/) { get; } | Получает заголовок `Newsgroups`: группы новостей, в которые была размещена статья Usenet (RFC 1036). Не является стандартом в электронной почте, где используется с другими значениями. |
| static [Received](../../aspose.email/headertype/received/) { get; } | Получает заголовок `Received`: запись, добавляемая каждым почтовым сервером, через который проходит сообщение (RFC 822). |
| static [References](../../aspose.email/headertype/references/) { get; } | Получает заголовок `References`: значения `Message-ID` предыдущих сообщений в переписке. |
| static [ReplyTo](../../aspose.email/headertype/replyto/) { get; } | Получает заголовок `Reply-To`: адреса, на которые следует отправлять ответы, если они отличаются от автора. |
| static [ReturnPath](../../aspose.email/headertype/returnpath/) { get; } | Получает заголовок `Return-Path`: адрес, на который возвращаются откаты (bounce): отправитель конверта (`MAIL FROM`), добавляемый при окончательной доставке. |
| static [ReturnReceiptTo](../../aspose.email/headertype/returnreceiptto/) { get; } | Получает заголовок `Return-Receipt-To`: запрашивает подтверждение доставки. Нестандартный и редко поддерживаемый; вместо него используйте `Disposition-Notification-To`. |
| static [Sender](../../aspose.email/headertype/sender/) { get; } | Получает заголовок `Sender`: лицо или агент, отправивший сообщение, если он отличается от автора в `From`. |
| static [Sensitivity](../../aspose.email/headertype/sensitivity/) { get; } | Получает заголовок `Sensitivity`: степень конфиденциальности сообщения: personal, private или company confidential. |
| static [Subject](../../aspose.email/headertype/subject/) { get; } | Получает заголовок `Subject`: тему сообщения. |
| static [To](../../aspose.email/headertype/to/) { get; } | Получает заголовок `To`: основные получатели. |
| static [XConfirmReadingTo](../../aspose.email/headertype/xconfirmreadingto/) { get; } | Получает заголовок `X-Confirm-Reading-To`: запрашивает подтверждение чтения. Не является стандартным и обычно игнорируется. |
| static [XMailer](../../aspose.email/headertype/xmailer/) { get; } | Получает заголовок `X-Mailer`: программное обеспечение, создавшее сообщение. |

## Методы

| Имя | Описание |
| --- | --- |
| override [Equals](../../aspose.email/headertype/equals/)(object) | Определяет, является ли указанный объект тем же типом заголовка. |
| override [GetHashCode](../../aspose.email/headertype/gethashcode/)() | Возвращает хеш-код типа заголовка. |
| override [ToString](../../aspose.email/headertype/tostring/)() | Возвращает имя заголовка, например `Return-Path`. |
| [implicit operator](../../aspose.email/headertype/op_implicit/) | Выполняет неявное преобразование из `HeaderType` в String. |

## Замечания

[`ToString`](./tostring/) returns the name of the header as it appears in a message, such as `Return-Path`.

### См. также

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


