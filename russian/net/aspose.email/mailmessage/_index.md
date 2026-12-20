---
title: "Класс MailMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.MailMessage. Представляет электронное сообщение, его заголовки, тело, вложения и получателей. Загружайте его из или сохраняйте в форматы EML, MSG, MHTML, HTML и другие, а также отправляйте с помощью почтовых клиентов."
type: docs
weight: 16610
url: /ru/net/aspose.email/mailmessage/
---
## MailMessage class

Представляет сообщение электронной почты: его заголовки, тело, вложения и получателей. Загружайте его из или сохраняйте в форматы EML, MSG, MHTML, HTML и другие, а также отправляйте с помощью почтовых клиентов.

```csharp
public class MailMessage : IDisposable, IEnumerable<MailMessage>, IMessage, 
    IPreferredTextEncodingProvider
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MailMessage](mailmessage/#constructor)() | Инициализирует новый экземпляр класса `MailMessage`: пустое сообщение. |
| [MailMessage](mailmessage/#constructor_1)(MailAddress, MailAddress) | Инициализирует новый экземпляр класса `MailMessage` с отправителем и получателем. |
| [MailMessage](mailmessage/#constructor_2)(string, string) | Инициализирует новый экземпляр класса `MailMessage` с отправителем и получателями. |
| [MailMessage](mailmessage/#constructor_3)(string, string, string, string) | Инициализирует новый экземпляр класса `MailMessage` с отправителем, получателями, темой и текстовым телом. |

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [AlternateViews](../../aspose.email/mailmessage/alternateviews/) { get; } | Получает альтернативные представления тела: обычный текст, HTML и другие версии. |
| virtual [Attachments](../../aspose.email/mailmessage/attachments/) { get; } | Получает вложения сообщения. |
| virtual [Bcc](../../aspose.email/mailmessage/bcc/) { get; set; } | Получает или задает получателей в поле BCC. |
| virtual [Body](../../aspose.email/mailmessage/body/) { get; set; } | Получает или задает текстовое тело сообщения. Если сообщение не содержит текстовой части, возвращается текст из [`HtmlBody`](./htmlbody/) без HTML‑разметки. |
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
| virtual [ReversePath](../../aspose.email/mailmessage/reversepath/) { get; set; } | Получает или задает адрес, на который возвращаются отскоки (заголовок `Return-Path`). При отправке сообщения он используется в качестве отправителя конверта вместо [`Sender`](./sender/) и [`From`](./from/). |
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
| static [Load](../../aspose.email/mailmessage/load/#load)(Stream) | Загружает сообщение из потока. Формат MSG определяется автоматически; любые другие данные читаются как EML. |
| static [Load](../../aspose.email/mailmessage/load/#load_2)(string) | Загружает сообщение из файла. Формат MSG определяется автоматически; любой другой файл читается как EML. |
| static [Load](../../aspose.email/mailmessage/load/#load_1)(Stream, LoadOptions) | Загружает сообщение из потока в формате, выбранном в параметрах. |
| static [Load](../../aspose.email/mailmessage/load/#load_3)(string, LoadOptions) | Загружает сообщение из файла в формате, выбранном в параметрах. |
| virtual [AddAlternateView](../../aspose.email/mailmessage/addalternateview/)(AlternateView) | Добавляет альтернативный вид тела к сообщению. |
| virtual [AddAttachment](../../aspose.email/mailmessage/addattachment/)(Attachment) | Добавляет вложение к сообщению. |
| virtual [AttachSignature](../../aspose.email/mailmessage/attachsignature/#attachsignature)(CmsSigner) | Создает подписанную копию сообщения (S/MIME). Копия доступна только для чтения. |
| virtual [AttachSignature](../../aspose.email/mailmessage/attachsignature/#attachsignature_2)(X509Certificate2) | Создает подписанную копию сообщения (S/MIME). Копия доступна только для чтения. |
| virtual [AttachSignature](../../aspose.email/mailmessage/attachsignature/#attachsignature_1)(CmsSigner, bool) | Создает подписанную копию сообщения (S/MIME). Копия доступна только для чтения. |
| virtual [AttachSignature](../../aspose.email/mailmessage/attachsignature/#attachsignature_3)(X509Certificate2, bool) | Создает подписанную копию сообщения (S/MIME). Копия доступна только для чтения. |
| virtual [CheckBounced](../../aspose.email/mailmessage/checkbounced/)() | Проверяет, является ли сообщение отклонением (отчетом о недоставке), и, если да, почему оно было отклонено. |
| virtual [CheckSignature](../../aspose.email/mailmessage/checksignature/)() | Проверяет подпись сообщения. |
| virtual [Clone](../../aspose.email/mailmessage/clone/)() | Создает копию сообщения. |
| [CreateReadReceipt](../../aspose.email/mailmessage/createreadreceipt/)(string, string) | Создает уведомление о прочтении сообщения. |
| virtual [Decrypt](../../aspose.email/mailmessage/decrypt/#decrypt)() | Расшифровывает сообщение с помощью сертификата, найденного в хранилище сертификатов. |
| virtual [Decrypt](../../aspose.email/mailmessage/decrypt/#decrypt_1)(X509Certificate2) | Расшифровывает сообщение с использованием указанного сертификата. |
| [Dispose](../../aspose.email/mailmessage/dispose/)() | Освобождает ресурсы, используемые сообщением, включая его вложения. |
| virtual [Encrypt](../../aspose.email/mailmessage/encrypt/#encrypt)(X509Certificate2) | Создает копию сообщения, зашифрованную для одного получателя (S/MIME). |
| virtual [Encrypt](../../aspose.email/mailmessage/encrypt/#encrypt_1)(X509Certificate2[]) | Создает копию сообщения, зашифрованную для нескольких получателей (S/MIME). |
| override [Equals](../../aspose.email/mailmessage/equals/)(object) | Определяет, равен ли указанный объект этому сообщению. |
| [GetAlternateViewContent](../../aspose.email/mailmessage/getalternateviewcontent/)(string) | Получает содержимое альтернативного представления указанного типа медиа. |
| [GetEnumerator](../../aspose.email/mailmessage/getenumerator/)() | Возвращает перечислитель, который перебирает элементы коллекции. |
| override [GetHashCode](../../aspose.email/mailmessage/gethashcode/)() | Возвращает хеш‑код сообщения. |
| virtual [GetHtmlBodyText](../../aspose.email/mailmessage/gethtmlbodytext/#gethtmlbodytext_1)(bool) | Получает текст HTML‑тела без разметки. |
| virtual [GetHtmlBodyText](../../aspose.email/mailmessage/gethtmlbodytext/#gethtmlbodytext)(HyperlinkRenderingCallback) | Получает текст HTML‑тела без разметки, отображая гиперссылки с помощью пользовательского метода. |
| virtual [Import](../../aspose.email/mailmessage/import/)(Stream) | Заменяет содержимое этого сообщения сообщением, считанным из потока в формате EML. |
| [RecomposeTnefContent](../../aspose.email/mailmessage/recomposetnefcontent/)() | Перестраивает вложение TNEF (winmail.dat) сообщения, загруженного из TNEF, чтобы оно отражало внесённые изменения в сообщение. |
| virtual [RemoveSignature](../../aspose.email/mailmessage/removesignature/)() | Возвращает копию подписанного сообщения без подписи. |
| virtual [Save](../../aspose.email/mailmessage/save/#save)(Stream) | Сохраняет сообщение в поток в формате EML. |
| virtual [Save](../../aspose.email/mailmessage/save/#save_2)(string) | Сохраняет сообщение в файл в формате EML, независимо от расширения файла. |
| virtual [Save](../../aspose.email/mailmessage/save/#save_1)(Stream, SaveOptions) | Сохраняет сообщение в поток в формате, выбранном в параметрах. |
| virtual [Save](../../aspose.email/mailmessage/save/#save_3)(string, SaveOptions) | Сохраняет сообщение в файл в формате, выбранном в параметрах. |
| virtual [SetHtmlBody](../../aspose.email/mailmessage/sethtmlbody/)(string, bool) | Устанавливает HTML‑тело, при необходимости определяя его кодировку. |
| override [ToString](../../aspose.email/mailmessage/tostring/)() | Возвращает строку, представляющую сообщение. |
| static [CheckSignature](../../aspose.email/mailmessage/checksignature/#checksignature)(Stream) | Проверяет подпись сообщения, считанного из потока в формате EML. |
| static [CheckSignature](../../aspose.email/mailmessage/checksignature/#checksignature_1)(string) | Проверяет подпись сообщения в файле EML. |

## Замечания

Загрузите сообщение с помощью [`Load`](./load/), сохраните его с помощью [`Save`](./save/). Без параметров [`Load`](./load/) определяет MSG, в остальных случаях читает EML, а [`Save`](./save/) записывает EML; передайте объект [`LoadOptions`](../loadoptions/) или [`SaveOptions`](../saveoptions/) для других форматов. Чтобы работать со свойствами, специфичными для Outlook, преобразуйте сообщение в [`MapiMessage`](../../aspose.email.mapi/mapimessage/).

## Примеры

В следующем примере показано, как создать новое электронное сообщение и сохранить его с помощью SaveOptions.

[C#]

```csharp
var message = new MailMessage
{
    // Установите тему сообщения, HTML‑тело и информацию об отправителе
    Subject = "New message created by Aspose.Email for .NET",
    HtmlBody = "<b>This line is in bold.</b> <br/> <br/>" +
               "<font color=blue>This line is in blue color</font>",
    From = new MailAddress("from@domain.com", "Sender Name", false)
};

// Добавьте получателей в поле TO и получателей в поле CC
message.To.Add(new MailAddress("to1@domain.com", "Recipient 1", false));
message.To.Add(new MailAddress("to2@domain.com", "Recipient 2", false));
message.CC.Add(new MailAddress("cc1@domain.com", "Recipient 3", false));
message.CC.Add(new MailAddress("cc2@domain.com", "Recipient 4", false));

// Сохраните сообщение в форматы EML, EMLX, MSG и MHTML
message.Save("CreateNewMailMessage_out.eml", SaveOptions.DefaultEml);
message.Save("CreateNewMailMessage_out.emlx", SaveOptions.CreateSaveOptions(MailMessageSaveType.EmlxFormat));
message.Save("CreateNewMailMessage_out.msg", SaveOptions.DefaultMsgUnicode);
message.Save("CreateNewMailMessage_out.mhtml", SaveOptions.DefaultMhtml);
```

[Visual Basic]

```csharp
' Create a new instance of MailMessage class
Dim message As MailMessage = New MailMessage()

' Set subject of the message, Html body and sender information
message.Subject = "New message created by Aspose.Email for .NET"
message.HtmlBody = "<b>This line is in bold.</b> <br/> <br/>" & "<font color=blue>This line is in blue color</font>"
message.From = New MailAddress("from@domain.com", "Sender Name", False)

' Add TO recipients and Add CC recipients
message.[To].Add(New MailAddress("to1@domain.com", "Recipient 1", False))
message.[To].Add(New MailAddress("to2@domain.com", "Recipient 2", False))
message.CC.Add(New MailAddress("cc1@domain.com", "Recipient 3", False))
message.CC.Add(New MailAddress("cc2@domain.com", "Recipient 4", False))

' Save message in EML, EMLX, MSG and MHTML formats
message.Save("CreateNewMailMessage_out.eml", SaveOptions.DefaultEml)
message.Save("CreateNewMailMessage_out.emlx", SaveOptions.CreateSaveOptions(MailMessageSaveType.EmlxFormat))
message.Save("CreateNewMailMessage_out.msg", SaveOptions.DefaultMsgUnicode)
message.Save("CreateNewMailMessage_out.mhtml", SaveOptions.DefaultMhtml)
```

### См. также

* interface [IMessage](../imessage/)
* interface [IPreferredTextEncodingProvider](../ipreferredtextencodingprovider/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


