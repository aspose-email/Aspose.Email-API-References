---
title: "Aspose::Email::MailMessage класс"
linktitle: "MailMessage"
articleTitle: "MailMessage"
second_title: "Aspose.Email for C++"
description: "Предоставляет возможность обрабатывать рендеринг гиперссылки в пользовательском стиле."
type: docs
weight: 10
url: /ru/cpp/aspose.email/mailmessage/
---

## MailMessage class

**Inherits:** Aspose::Email::IPreferredTextEncodingProvider, Aspose::Email::IMessage

Предоставляет возможность обрабатывать рендеринг гиперссылки в пользовательском стиле.

Представляет электронное сообщение. Позволяет получать доступ к свойствам сообщения, например к теме, телу, отправителю и адресам получателей и т.д. Также его можно отправлять и доставлять с помощью поддерживаемых почтовых протоколов.

В следующем примере показано, как создать новое электронное сообщение и сохранить его с помощью SaveOptions.

```csharp
var message = new MailMessage
{
 // Установите тему сообщения, HTML‑тело и информацию об отправителе
    Subject = "New message created by Aspose.Email for .NET",
    HtmlBody = "<b>This line is in bold.</b> <br/> <br/>" +
 "<font color=blue>This line is in blue color</font>",
    From = new MailAddress("from@domain.com", "Sender Name", false)
};
 
// Добавьте получателей TO и получателей CC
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

```vb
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

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MailMessage (5 overloads)](./mailmessage/) | Инициализирует новый экземпляр класса MailMessage. |

## Методы

| Имя | Описание |
| --- | --- |
| [AddAlternateView](./addalternateview/) | Добавьте альтернативный вид к сообщению |
| [AddAttachment](./addattachment/) | Добавьте вложение к сообщению |
| [BuildDeliveryStatusNotificationString](./builddeliverystatusnotificationstring/) |  |
| [CheckBounced](./checkbounced/) | Проверяет, может ли это сообщение рассматриваться как сообщение‑отклик. |
| [Clone](./clone/) | Клонирует этот экземпляр |
| [CreateContentData](./createcontentdata/) |  |
| [CreateDKIMContentData](./createdkimcontentdata/) |  |
| [CreateReadReceipt](./createreadreceipt/) | Создаёт уведомление о прочтении. |
| [Dispose (2 overloads)](./dispose/) | Освобождает все ресурсы, используемые MailMessage |
| [Equals](./equals/) | Определяет, равен ли указанный объект текущему объекту. |
| [ForceTextContentType](./forcetextcontenttype/) |  |
| [get_AlternateViews](./get_alternateviews/) | Получает коллекцию альтернативных видов сообщения |
| [get_Attachments](./get_attachments/) | Получает коллекцию вложений сообщения |
| [get_Bcc](./get_bcc/) | Получает коллекцию адресов, содержащую получателей BCC сообщения |
| [get_Body](./get_body/) | Получает текстовое представление тела сообщения. Если в сообщении присутствует часть text/plain, свойство возвращает её текстовые данные. В противном случае свойство возвращает текстовое содержимое свойства HtmlBody без HTML‑разметки. |
| [get_BodyEncoding](./get_bodyencoding/) | Получает кодировку тела |
| [get_BodyType](./get_bodytype/) | Получает тип тела. |
| [get_Categories](./get_categories/) | Получает категории сообщения Exchange |
| [get_CC](./get_cc/) | Получает коллекцию адресов, содержащую получателей CC |
| [get_Date](./get_date/) | Получает дату сообщения |
| [get_DeliveryNotificationOptions](./get_deliverynotificationoptions/) | Получает уведомления о доставке |
| [get_Epilogue](./get_epilogue/) | Получает эпилоговый текст. Он расположен после последней границы. |
| [get_ExtendedProperties](./get_extendedproperties/) | Получает расширенные свойства сообщения. |
| [get_From](./get_from/) | Получает адрес отправителя |
| [get_Headers](./get_headers/) | Получает коллекцию заголовков сообщения |
| [get_HtmlBody](./get_htmlbody/) | Получает HTML‑тело |
| [get_IsBodyHtml](./get_isbodyhtml/) | Получает значение, указывающее, находится ли тело сообщения в HTML |
| [get_IsDraft](./get_isdraft/) | Получает значение, указывающее, было ли сообщение отправлено. |
| [get_IsEmpty](./get_isempty/) |  |
| [get_IsEncrypted](./get_isencrypted/) | Получает значение, указывающее, зашифровано ли сообщение. |
| [get_IsRead](./get_isread/) |  |
| [get_IsReadOnly](./get_isreadonly/) | Получает значение, указывающее, является ли сообщение только для чтения |
| [get_IsSigned](./get_issigned/) | Получает значение, указывающее, подписано ли сообщение. |
| [get_ItemId](./get_itemid/) | Представляет идентификационную информацию о сообщении в почтовом ящике. |
| [get_LinkedResources](./get_linkedresources/) | Получает коллекцию связанных ресурсов сообщения |
| [get_ListUnsubscribe](./get_listunsubscribe/) | Поле List-Unsubscribe описывает команду (желательно с использованием почты) для непосредственной отписки пользователя (удаления его из списка). Для получения более подробной информации см. https://tools.ietf.org/html/rfc2369 |
| [get_Message](./get_message/) |  |
| [get_MessageId](./get_messageid/) | Получает идентификатор сообщения |
| [get_OriginalIsTnef](./get_originalistnef/) | Получает значение, указывающее, находится ли оригинальное сообщение EML в формате TNEF. |
| [get_Preamble](./get_preamble/) | Получает текст преамбулы. Он расположен перед первой границей и обычно содержит пояснительную заметку для читателей, не поддерживающих MIME. |
| [get_PreferredTextEncoding](./get_preferredtextencoding/) | Получает предпочтительную кодировку для всех текстовых свойств |
| [get_PreserveTnefAttachment](./get_preservetnefattachment/) | Управляет поведением загрузки/сохранения вложения TNEF |
| [get_Priority](./get_priority/) | Получает приоритет сообщения |
| [get_ReadReceiptRequested](./get_readreceiptrequested/) |  |
| [get_ReadReceiptTo](./get_readreceiptto/) | Получает адрес уведомления о прочтении. |
| [get_ReplyToList](./get_replytolist/) | Получает список адресов для ответа в почтовом сообщении |
| [get_ReversePath](./get_reversepath/) | Получает адрес ReversePath |
| [get_Sender](./get_sender/) | Получает адрес отправителя |
| [get_Sensitivity](./get_sensitivity/) | Получает чувствительность сообщения |
| [get_Subject](./get_subject/) | Получает строку темы |
| [get_SubjectEncoding](./get_subjectencoding/) | Получает кодировку темы |
| [get_SuppressBcc](./get_suppressbcc/) | Указывает, подавлен ли заголовок Bcc в MIME. |
| [get_TimeZoneOffset](./get_timezoneoffset/) | Получает смещение от всемирного координированного времени (UTC) для дат сообщения. Это свойство определяет разницу часового пояса между локальным временем и UTC. |
| [get_TnefAttachment](./get_tnefattachment/) | Получает вложение TNEF. |
| [get_To](./get_to/) | Получает коллекцию адресов, содержащую получателей сообщения |
| [get_VentLicense](./get_ventlicense/) | Это сохраняет состояние лицензирования предприятия вместо двух очевидных полей, таких как строковое значение водяного знака и некоторый индикатор, указывающий, установлена ли лицензия. |
| [get_XMailer](./get_xmailer/) | Получает X-Mailer — программное обеспечение, которое создало сообщение электронной почты |
| [GetAlternateViewContent](./getalternateviewcontent/) | Получает содержимое в виде строки из указанного AlternateView. |
| [GetEmlStream](./getemlstream/) |  |
| [GetHashCode](./gethashcode/) | Возвращает хеш-код для объекта |
| [GetHeadersAsString](./getheadersasstring/) |  |
| [GetHtmlBodyText (2 overloads)](./gethtmlbodytext/) | Получает html‑тело сообщения как обычный текст. Этот метод разбирает свойство HtmlBody и возвращает содержимое в виде простого текста, игнорируя html‑разметку. |
| [GetHtmlView](./gethtmlview/) |  |
| [GetLinkedResourceCount](./getlinkedresourcecount/) | Получает количество связанных ресурсов сообщения и связанных ресурсов альтернативного представления. |
| [GetTextPlainView](./gettextplainview/) |  |
| [Import](./import/) | Заполняет объект T:System::Runtime::Serialization::SerializationInfo данными, необходимыми для сериализации целевого объекта. |
| [ImportHeaders (2 overloads)](./importheaders/) |  |
| [ListAttachmentBase](./listattachmentbase/) |  |
| [Load (4 overloads)](./load/) | Загрузить сообщение из потока |
| [LoadInternal (2 overloads)](./loadinternal/) | Загрузить сообщение из потока. ПРИМЕЧАНИЕ!!! Вызовите этот метод, если вам не нужно увеличивать кредит потребления клиента для Dynabic.Metered. |
| [LoadMessageStructure](./loadmessagestructure/) | Загружает структуру сообщения и индексы частей тела поиска текста и html‑тела. |
| [OnConversionProgress](./onconversionprogress/) |  |
| [RecomposeTnefContent](./recomposetnefcontent/) | Составляет содержимое TNEF. Обратите внимание, что вложение tnef формируется, если сообщение изначально содержало TNEF и было загружено без флага FileCompatibilityMode.PreserveTnefAttachments. То есть этот метод не создает tnef‑сообщение из обычного. |
| [Replace](./replace/) |  |
| [Save (4 overloads)](./save/) | Сохранить сообщение как поток. |
| [Send](./send/) |  |
| [set_Bcc](./set_bcc/) | Устанавливает коллекцию адресов, содержащую получателей BCC сообщения. |
| [set_Body](./set_body/) | Устанавливает представление тела сообщения в виде обычного текста. Если в сообщении присутствует часть text/plain, свойство возвращает её текстовые данные. В противном случае свойство возвращает текстовое содержимое свойства HtmlBody без html‑разметки. |
| [set_BodyEncoding](./set_bodyencoding/) | Устанавливает кодировку тела. |
| [set_Categories](./set_categories/) | Устанавливает категории сообщения Exchange. |
| [set_CC](./set_cc/) | Устанавливает коллекцию адресов, содержащую получателей CC. |
| [set_Date](./set_date/) | Устанавливает дату сообщения. |
| [set_DeliveryNotificationOptions](./set_deliverynotificationoptions/) | Устанавливает уведомления о доставке. |
| [set_Epilogue](./set_epilogue/) | Устанавливает эпилоговый текст. Он располагается после последней границы. |
| [set_From (2 overloads)](./set_from/) | Устанавливает адрес отправителя. |
| [set_HtmlBody](./set_htmlbody/) | Устанавливает html‑тело. |
| [set_IsBodyHtml](./set_isbodyhtml/) | Устанавливает значение, указывающее, находится ли тело сообщения в формате Html. |
| [set_IsDraft](./set_isdraft/) | Устанавливает значение, указывающее, было ли сообщение отправлено. |
| [set_ItemId](./set_itemid/) | Представляет идентификационную информацию о сообщении в почтовом ящике. |
| [set_ListUnsubscribe](./set_listunsubscribe/) | Поле List-Unsubscribe описывает команду (желательно с использованием почты) для непосредственной отписки пользователя (удаления его из списка). Для получения более подробной информации см. https://tools.ietf.org/html/rfc2369 |
| [set_MessageId](./set_messageid/) | Устанавливает идентификатор сообщения. |
| [set_Preamble](./set_preamble/) | Устанавливает преамбулу текста. Она располагается перед первой границей и обычно включает пояснительную заметку для читателей, не поддерживающих MIME. |
| [set_PreferredTextEncoding](./set_preferredtextencoding/) | Устанавливает предпочтительную кодировку для всех текстовых свойств |
| [set_PreserveTnefAttachment](./set_preservetnefattachment/) | Управляет поведением загрузки/сохранения вложения TNEF |
| [set_Priority](./set_priority/) | Устанавливает приоритет сообщения |
| [set_ReadReceiptRequested](./set_readreceiptrequested/) |  |
| [set_ReadReceiptTo (2 overloads)](./set_readreceiptto/) | Устанавливает адрес уведомления о прочтении. |
| [set_ReplyToList (3 overloads)](./set_replytolist/) |  |
| [set_ReversePath](./set_reversepath/) | Устанавливает адрес ReversePath |
| [set_Sender (2 overloads)](./set_sender/) | Устанавливает адрес отправителя |
| [set_Sensitivity](./set_sensitivity/) | Устанавливает чувствительность сообщения |
| [set_Subject](./set_subject/) | Устанавливает строку темы |
| [set_SubjectEncoding](./set_subjectencoding/) | Устанавливает кодировку темы |
| [set_SuppressBcc](./set_suppressbcc/) | Указывает, подавлен ли заголовок Bcc в MIME. |
| [set_TimeZoneOffset](./set_timezoneoffset/) | Устанавливает смещение от всемирного координированного времени (UTC) для дат сообщения. Это свойство определяет разницу часового пояса между местным временем и UTC. |
| [set_TnefAttachment](./set_tnefattachment/) | Получает вложение TNEF. |
| [set_To (3 overloads)](./set_to/) |  |
| [set_XMailer](./set_xmailer/) | Устанавливает X-Mailer — программное обеспечение, которое создало электронное сообщение |
| [SetContent](./setcontent/) |  |
| [SetHtmlBody (2 overloads)](./sethtmlbody/) | Устанавливает HTML‑тело. |
| [SetMessageId](./setmessageid/) |  |
| [SetVentureLicense](./setventurelicense/) | Все продукты Aspose должны реализовать этот метод. Он вызывается продуктом GroupDocs, чтобы указать, лицензирован ли сам GroupDocs, и задать пользовательский водяной знак. Когда GroupDocs лицензирован, этот экземпляр документа также должен вести себя как лицензированный, даже если продукт Aspose не лицензирован. |
| [ToString](./tostring/) | Возвращает строку, представляющую текущий объект. |
| [TryGetEncodingFromHtmlBody](./trygetencodingfromhtmlbody/) |  |
| [ValidateMessage (2 overloads)](./validatemessage/) | Проверяет сообщение eml на соответствие спецификации MIME. |
| [Aspose::Email::Clients::Google::Commands::MessageAPI::V1::GetMessageCommand](./asposeemailclientsgooglecommandsmessageapiv1getmessagecommand/) |  |
| [Aspose::Email::Clients::Graph::GraphClientV1](./asposeemailclientsgraphgraphclientv1/) |  |
| [Aspose::Email::Clients::Graph::V1::Commands::CreateMailMessageCommand](./asposeemailclientsgraphv1commandscreatemailmessagecommand/) |  |
| [Aspose::Email::Clients::Graph::V1::Commands::SendMailMessageCommand](./asposeemailclientsgraphv1commandssendmailmessagecommand/) |  |
| [Aspose::Email::Clients::Graph::V1::Commands::UpdateMailMessageCommand](./asposeemailclientsgraphv1commandsupdatemailmessagecommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::FetchMessageGrCommand](./asposeemailclientsimapcommandsfetchmessagegrcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::FetchMessagesGrCommand](./asposeemailclientsimapcommandsfetchmessagesgrcommand/) |  |
| [Aspose::Email::Mapi::MailMessageInterpretor](./asposeemailmapimailmessageinterpretor/) |  |
| [Aspose::Email::Mapi::MapiMessage](./asposeemailmapimapimessage/) |  |
| [attachments](./attachments/) |  |
| [body](./body/) |  |
| [bodyEncoding](./bodyencoding/) |  |
| [bodyHtml](./bodyhtml/) |  |
| [boundaries](./boundaries/) |  |
| [ConversionProgressEvent](./conversionprogressevent/) | Событие для уведомления пользователя о прогрессе конвертации/сохранения. |
| [deliveryStatusNotification](./deliverystatusnotification/) |  |
| [disposed](./disposed/) |  |
| [isBodyHtml](./isbodyhtml/) |  |
| [isProcessedByMboxrdStorageWriter](./isprocessedbymboxrdstoragewriter/) | Свойство истинно, если текущее сообщение обрабатывается MboxrdStorageWriter. См. EMAILNET-38895 и EMAILNET-39005 |
| [linkedResources](./linkedresources/) |  |
| [message](./message/) |  |
| [views](./views/) |  |

