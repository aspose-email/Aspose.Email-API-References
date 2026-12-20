---
title: "Класс AmpMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Amp.AmpMessage. Сообщение, позволяющее отправителям включать AMP‑компоненты в электронные письма"
type: docs
weight: 120
url: /ru/net/aspose.email.amp/ampmessage/
---
## AmpMessage class

Сообщение, которое позволяет отправителям включать AMP‑компоненты в электронные письма.

```csharp
public class AmpMessage : MailMessage
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [AmpMessage](ampmessage/)() | Инициализирует новый экземпляр класса [`MailMessage`](../../aspose.email/mailmessage/)  |

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [AlternateViews](../../aspose.email/mailmessage/alternateviews/) { get; } | Получает альтернативные представления тела: обычный текст, HTML и другие версии. |
| virtual [AmpHtmlBody](../../aspose.email.amp/ampmessage/amphtmlbody/) { get; set; } | Получает представление AmpHtml тела сообщения. |
| virtual [Attachments](../../aspose.email/mailmessage/attachments/) { get; } | Получает вложения сообщения. |
| virtual [Bcc](../../aspose.email/mailmessage/bcc/) { get; set; } | Получает или задает получателей в поле BCC. |
| virtual [Body](../../aspose.email/mailmessage/body/) { get; set; } | Получает или задает тело в виде обычного текста. Когда сообщение не содержит части обычного текста, возвращается текст из [`HtmlBody`](../../aspose.email/mailmessage/htmlbody/) без HTML‑разметки. |
| virtual [BodyEncoding](../../aspose.email/mailmessage/bodyencoding/) { get; set; } | Получает или задает кодировку символов тела. |
| [BodyType](../../aspose.email/mailmessage/bodytype/) { get; } | Получает формат тела: обычный текст, HTML или RTF. |
| virtual [CC](../../aspose.email/mailmessage/cc/) { get; set; } | Получает или задает получателей в поле CC. |
| virtual [Date](../../aspose.email/mailmessage/date/) { get; set; } | Получает или задает дату и время сообщения (заголовок `Date`). |
| virtual [DeliveryNotificationOptions](../../aspose.email/mailmessage/deliverynotificationoptions/) { get; set; } | Получает или задает момент, когда SMTP‑сервер отправляет уведомление о статусе доставки отправителю. |
| [Epilogue](../../aspose.email/mailmessage/epilogue/) { get; set; } | Получает или задает текст после последней границы MIME в сообщении. |
| virtual [From](../../aspose.email/mailmessage/from/) { get; set; } | Получает или задает автора сообщения (заголовок `From`). |
| virtual [Headers](../../aspose.email/mailmessage/headers/) { get; } | Получает заголовки сообщения. |
| virtual [HtmlBody](../../aspose.email/mailmessage/htmlbody/) { get; set; } | Получает или задает HTML‑тело. |
| virtual [IsBodyHtml](../../aspose.email/mailmessage/isbodyhtml/) { get; set; } | Получает или задает значение, указывающее, является ли тело HTML. |
| virtual [IsDraft](../../aspose.email/mailmessage/isdraft/) { get; set; } | Получает или задает значение, указывающее, является ли сообщение черновиком, который не был отправлен (заголовок `X-Unsent`). |
| virtual [IsEncrypted](../../aspose.email/mailmessage/isencrypted/) { get; } | Получает значение, указывающее, зашифровано ли сообщение (S/MIME). |
| virtual [IsReadOnly](../../aspose.email/mailmessage/isreadonly/) { get; } | Получает значение, указывающее, является ли сообщение только для чтения, как подписанная копия. |
| virtual [IsSigned](../../aspose.email/mailmessage/issigned/) { get; } | Получает значение, указывающее, подписано ли сообщение цифровой подписью. |
| virtual [ItemId](../../aspose.email/mailmessage/itemid/) { get; } | Получает идентификаторы сообщения в почтовом ящике, из которого оно было получено. |
| virtual [LinkedResources](../../aspose.email/mailmessage/linkedresources/) { get; } | Получает ресурсы, встроенные в HTML‑тело, такие как изображения. |
| virtual [MessageId](../../aspose.email/mailmessage/messageid/) { get; set; } | Получает или задает уникальный идентификатор сообщения (заголовок `Message-ID`). |
| virtual [OriginalIsTnef](../../aspose.email/mailmessage/originalistnef/) { get; } | Получает значение, указывающее, было ли сообщение загружено из данных TNEF (winmail.dat). |
| [Preamble](../../aspose.email/mailmessage/preamble/) { get; set; } | Получает или задает текст перед первой границей MIME, обычно заметка для почтовых клиентов, не поддерживающих MIME. |
| [PreferredTextEncoding](../../aspose.email/mailmessage/preferredtextencoding/) { get; set; } | Получает или задает кодировку, используемую для всего текста сообщения, когда другая кодировка не указана. |
| virtual [Priority](../../aspose.email/mailmessage/priority/) { get; set; } | Получает или задает приоритет сообщения: обычный, низкий или высокий. |
| [ReadReceiptTo](../../aspose.email/mailmessage/readreceiptto/) { get; set; } | Получает или задает адреса, на которые запрашивается уведомление о прочтении (заголовок `Disposition-Notification-To`). |
| virtual [ReplyToList](../../aspose.email/mailmessage/replytolist/) { get; set; } | Получает или задает адреса, куда должны отправляться ответы (заголовок `Reply-To`). |
| virtual [ReversePath](../../aspose.email/mailmessage/reversepath/) { get; set; } | Получает или задает адрес, на который возвращаются отказы доставки (заголовок `Return-Path`). При отправке сообщения он используется в качестве отправителя конверта вместо [`Sender`](../../aspose.email/mailmessage/sender/) и [`From`](../../aspose.email/mailmessage/from/). |
| virtual [Sender](../../aspose.email/mailmessage/sender/) { get; set; } | Получает или задает агент, который отправил сообщение от имени автора (заголовок `Sender`). |
| virtual [Sensitivity](../../aspose.email/mailmessage/sensitivity/) { get; set; } | Получает или задает уровень конфиденциальности сообщения: личное, частное или корпоративно конфиденциальное. |
| virtual [Subject](../../aspose.email/mailmessage/subject/) { get; set; } | Получает или задает тему сообщения. |
| virtual [SubjectEncoding](../../aspose.email/mailmessage/subjectencoding/) { get; set; } | Получает или задает кодировку символов темы. |
| [TimeZoneOffset](../../aspose.email/mailmessage/timezoneoffset/) { get; set; } | Получает или задает смещение от UTC, с которым записываются даты сообщения. |
| virtual [To](../../aspose.email/mailmessage/to/) { get; set; } | Получает или задает получателей в поле To. |
| virtual [XMailer](../../aspose.email/mailmessage/xmailer/) { get; set; } | Получает или задает программное обеспечение, создавшее сообщение (заголовок `X-Mailer`). |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [AddAlternateView](../../aspose.email/mailmessage/addalternateview/)(AlternateView) | Добавляет альтернативный вид тела к сообщению. |
| [AddAmpComponent](../../aspose.email.amp/ampmessage/addampcomponent/)(AmpComponent) | Добавить компонент Amp к этому сообщению. |
| virtual [AddAttachment](../../aspose.email/mailmessage/addattachment/)(Attachment) | Добавляет вложение к сообщению. |
| virtual [AttachSignature](../../aspose.email/mailmessage/attachsignature/)(CmsSigner) | Создает подписанную копию сообщения (S/MIME). Копия доступна только для чтения. |
| virtual [AttachSignature](../../aspose.email/mailmessage/attachsignature/)(X509Certificate2) | Создает подписанную копию сообщения (S/MIME). Копия доступна только для чтения. |
| virtual [AttachSignature](../../aspose.email/mailmessage/attachsignature/)(CmsSigner, bool) | Создает подписанную копию сообщения (S/MIME). Копия доступна только для чтения. |
| virtual [AttachSignature](../../aspose.email/mailmessage/attachsignature/)(X509Certificate2, bool) | Создает подписанную копию сообщения (S/MIME). Копия доступна только для чтения. |
| virtual [CheckBounced](../../aspose.email/mailmessage/checkbounced/)() | Проверяет, является ли сообщение отклонением (отчетом о недоставке), и, если да, почему оно было отклонено. |
| virtual [CheckSignature](../../aspose.email/mailmessage/checksignature/)() | Проверяет подпись сообщения. |
| virtual [Clone](../../aspose.email/mailmessage/clone/)() | Создает копию сообщения. |
| [CreateReadReceipt](../../aspose.email/mailmessage/createreadreceipt/)(string, string) | Создает уведомление о прочтении сообщения. |
| virtual [Decrypt](../../aspose.email/mailmessage/decrypt/)() | Расшифровывает сообщение с помощью сертификата, найденного в хранилище сертификатов. |
| virtual [Decrypt](../../aspose.email/mailmessage/decrypt/)(X509Certificate2) | Расшифровывает сообщение с использованием указанного сертификата. |
| [Dispose](../../aspose.email/mailmessage/dispose/)() | Освобождает ресурсы, используемые сообщением, включая его вложения. |
| virtual [Encrypt](../../aspose.email/mailmessage/encrypt/)(X509Certificate2) | Создает копию сообщения, зашифрованную для одного получателя (S/MIME). |
| virtual [Encrypt](../../aspose.email/mailmessage/encrypt/)(X509Certificate2[]) | Создает копию сообщения, зашифрованную для нескольких получателей (S/MIME). |
| override [Equals](../../aspose.email/mailmessage/equals/)(object) | Определяет, равен ли указанный объект этому сообщению. |
| [GetAlternateViewContent](../../aspose.email/mailmessage/getalternateviewcontent/)(string) | Получает содержимое альтернативного представления указанного типа медиа. |
| [GetEnumerator](../../aspose.email/mailmessage/getenumerator/)() | Возвращает перечислитель, который перебирает элементы коллекции. |
| override [GetHashCode](../../aspose.email/mailmessage/gethashcode/)() | Возвращает хеш‑код сообщения. |
| virtual [GetHtmlBodyText](../../aspose.email/mailmessage/gethtmlbodytext/)(bool) | Получает текст HTML‑тела без разметки. |
| virtual [GetHtmlBodyText](../../aspose.email/mailmessage/gethtmlbodytext/)(HyperlinkRenderingCallback) | Получает текст HTML‑тела без разметки, отображая гиперссылки с помощью пользовательского метода. |
| virtual [Import](../../aspose.email/mailmessage/import/)(Stream) | Заменяет содержимое этого сообщения сообщением, считанным из потока в формате EML. |
| [RecomposeTnefContent](../../aspose.email/mailmessage/recomposetnefcontent/)() | Перестраивает вложение TNEF (winmail.dat) сообщения, загруженного из TNEF, чтобы оно отражало внесённые изменения в сообщение. |
| virtual [RemoveSignature](../../aspose.email/mailmessage/removesignature/)() | Возвращает копию подписанного сообщения без подписи. |
| virtual [Save](../../aspose.email/mailmessage/save/)(Stream) | Сохраняет сообщение в поток в формате EML. |
| virtual [Save](../../aspose.email/mailmessage/save/)(string) | Сохраняет сообщение в файл в формате EML, независимо от расширения файла. |
| override [Save](../../aspose.email.amp/ampmessage/save/#save_1)(Stream, SaveOptions) | Сохранить сообщение как поток |
| virtual [Save](../../aspose.email/mailmessage/save/)(string, SaveOptions) | Сохраняет сообщение в файл в формате, выбранном в параметрах. |
| virtual [SetHtmlBody](../../aspose.email/mailmessage/sethtmlbody/)(string, bool) | Устанавливает HTML‑тело, при необходимости определяя его кодировку. |
| override [ToString](../../aspose.email/mailmessage/tostring/)() | Возвращает строку, представляющую сообщение. |

### См. также

* class [MailMessage](../../aspose.email/mailmessage/)
* namespace [Aspose.Email.Amp](../../aspose.email.amp/)
* assembly [Aspose.Email](../../)


