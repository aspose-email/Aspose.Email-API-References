---
title: "Класс Aspose::Email::Mapi::MapiMessage"
linktitle: "MapiMessage"
articleTitle: "MapiMessage"
second_title: "Aspose.Email for C++"
description: "Представляет документ формата Outlook Message, который можно разобрать."
type: docs
weight: 10
url: /ru/cpp/aspose.email.mapi/mapimessage/
---

## MapiMessage class

**Inherits:** Aspose::Email::Mapi::MapiMessageItemBase

Представляет документ формата Outlook Message, который можно разобрать.

Экземпляры класса MapiMessage используются для представления файлов документов Microsoft Outlook Message, которые анализируются классом MapiMessageReader. Чтобы получить доступ к отправителю, получателю и содержимому электронного сообщения, используйте соответствующие свойства класса MapiMessage.

Следующий пример демонстрирует, как читать файлы Outlook Message.

```csharp
 //Открыть файлы Outlook Message
 MapiMessage msg = MapiMessage.Load(@"c:\outlookmessage.msg");
 
//читать тему
Console.WriteLine("Subject:" + msg.Subject);
 
//имя отправителя
Console.WriteLine("From:" + msg.SenderName);
 
//тело сообщения
Console.WriteLine("Body:" + msg.Body);
 
//Вложения
foreach(MapiAttachment att in msg.Attachments)
{
    Console.WriteLine("Attachment Name:"+att.FileName);
    att.Save(att.FileName);
}
```

```vb
'Open Outlook Message files
Dim msg As MapiMessage = MapiMessage.Load("c:\outlookmessage.msg")
 
'read subject
Console.WriteLine("Subject:" + msg.Subject)
 
'sender name
Console.WriteLine("From:" + msg.SenderName)
 
'message body
Console.WriteLine("Body:" + msg.Body)
 
'Attachments
For Each att As MapiAttachment In msg.Attachments
    Console.WriteLine("Attachment Name:" + att.FileName)
    att.Save(att.FileName)
Next
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiMessage (7 overloads)](./mapimessage/) | Инициализирует новый экземпляр класса MapiMessage. |

## Методы

| Имя | Описание |
| --- | --- |
| [AddCustomProperty (2 overloads)](./addcustomproperty/) | Добавляет пользовательское свойство. |
| [AddEmbeddedImageToRtfBody](./addembeddedimagetortfbody/) | Добавляет строковые данные, представляющие встроенное изображение, в тело rtf. |
| [ChangeMessageClass](./changemessageclass/) | Изменяет тип сообщения на указанное значение. |
| [CheckBounced](./checkbounced/) | Проверяет, может ли это сообщение рассматриваться как сообщение‑отклик. |
| [Clone](./clone/) | Создаёт новый объект, являющийся копией текущего экземпляра. |
| [ConvertToMapiMessage](./converttomapimessage/) | Преобразует элемент в MapiMessage. Устанавливает MessageClass, Subject, Mileage и Billing. |
| [ConvertToUnicode](./converttounicode/) | Преобразует ASCII‑сообщение в Unicode. |
| [CovertToUnicode](./coverttounicode/) |  |
| [DestroyAttachments](./destroyattachments/) | Уничтожает вложения в указанных файлах сообщений Outlook. DestroyAttachments будет игнорировать разбор вложений. |
| [FromMailMessage (4 overloads)](./frommailmessage/) | Создаёт экземпляр MapiMessage из MailMessage. |
| [FromObjectData](./fromobjectdata/) | Создаёт MapiMessage из данных объекта. |
| [FromProperties (2 overloads)](./fromproperties/) | Создаёт экземпляр MapiMessage из коллекции свойств Mapi. |
| [FromStreamInternal](./fromstreaminternal/) |  |
| [get_ClientSubmitTime](./get_clientsubmittime/) | Получает дату и время отправки сообщения отправителем. |
| [get_ConversationTopic](./get_conversationtopic/) | Получает тему первого сообщения в цепочке разговора. |
| [get_DeliveryTime](./get_deliverytime/) | Получает дату и время доставки сообщения. |
| [get_DisplayBcc](./get_displaybcc/) | Получает список отображаемых имён всех получателей скрытой копии (BCC), разделённых точками с запятой (;). |
| [get_DisplayCc](./get_displaycc/) | Получает список отображаемых имён всех получателей копии (CC), разделённых точками с запятой (;). |
| [get_DisplayName](./get_displayname/) | Получает отображаемое имя сообщения. |
| [get_DisplayNamePrefix](./get_displaynameprefix/) | Получает префикс отображаемого имени. |
| [get_DisplayTo](./get_displayto/) | Получает список отображаемых имён основных получателей (To), разделённых точками с запятой (;). |
| [get_Flags](./get_flags/) | Возвращает флаги сообщения. |
| [get_Headers](./get_headers/) | Получает заголовки транспортного сообщения |
| [get_InternetMessageId](./get_internetmessageid/) | Получает идентификатор сообщения. |
| [get_IsEncrypted](./get_isencrypted/) | Получает значение, указывающее, зашифровано ли сообщение. |
| [get_IsSigned](./get_issigned/) | Получает значение, указывающее, подписано ли сообщение. |
| [get_IsTemplate](./get_istemplate/) | Определяет, является ли сообщение шаблоном Outlook (.oft). |
| [get_MessageFormat](./get_messageformat/) | Получает формат сообщения Outlook. |
| [get_NormalizedSubject](./get_normalizedsubject/) | Получает нормализованную тему сообщения. |
| [get_ReadReceiptRequested](./get_readreceiptrequested/) | Получает значение, указывающее, запрошено ли подтверждение о прочтении. |
| [get_ReplyTo](./get_replyto/) | Получает имена получателей для ответа. |
| [get_SenderAddressType](./get_senderaddresstype/) | Получает тип электронного адреса отправителя сообщения. |
| [get_SenderEmailAddress](./get_senderemailaddress/) | Получает электронный адрес отправителя сообщения. |
| [get_SenderName](./get_sendername/) | Получает отображаемое имя отправителя сообщения. |
| [get_SenderSmtpAddress](./get_sendersmtpaddress/) | Получает электронный адрес отправителя сообщения. |
| [get_SentRepresentingAddressType](./get_sentrepresentingaddresstype/) | Получает тип адреса для пользователя обмена сообщениями, представленного отправителем. |
| [get_SentRepresentingEmailAddress](./get_sentrepresentingemailaddress/) | Получает адрес электронной почты для пользователя обмена сообщениями, представленного отправителем. |
| [get_SentRepresentingName](./get_sentrepresentingname/) | Получает отображаемое имя для пользователя обмена сообщениями, представленного отправителем. |
| [get_SentRepresentingSmtpAddress](./get_sentrepresentingsmtpaddress/) | Получает адрес электронной почты для пользователя обмена сообщениями, представленного отправителем. |
| [get_TransportMessageHeaders](./get_transportmessageheaders/) | Получает информацию о конверте сообщения, специфичную для транспортного протокола. |
| [GetAddressType](./getaddresstype/) |  |
| [GetBlankMapiMessage](./getblankmapimessage/) |  |
| [GetCustomProperties](./getcustomproperties/) | Получает коллекцию пользовательских MapiProperties. |
| [GetSize](./getsize/) | Получает общий размер значений свойств сообщения. |
| [ImportCalendarToMapiMessage (2 overloads)](./importcalendartomapimessage/) | Импортирует iCalendar в MapiMessage . |
| [IsMsgFormat (2 overloads)](./ismsgformat/) | Определяет, имеет ли указанный поток формат MSG. |
| [Load (4 overloads)](./load/) | Загружает сообщение из потока. |
| [LoadFromTnef (2 overloads)](./loadfromtnef/) | Загружает сообщение из структуры данных Transport Neutral Encapsulation Format (TNEF) |
| [LoadInternal](./loadinternal/) | Загружает сообщение из потока с дополнительными параметрами. ПРИМЕЧАНИЕ!!! Вызовите этот метод, если вам не нужно увеличивать кредит потребления клиента для Dynabic.Metered. |
| [MakeTemplate](./maketemplate/) |  |
| [OnConversionProgress](./onconversionprogress/) |  |
| [RemoveAttachments](./removeattachments/) | Удаляет все вложения из указанных файлов Outlook Message. |
| [Save (4 overloads)](./save/) | Сохраняет в указанный поток как Msg . |
| [SaveAsTemplate (2 overloads)](./saveastemplate/) | Сохраняет в указанный поток как шаблон файла Outlook (формат OFT). |
| [SaveAsTnef (2 overloads)](./saveastnef/) | Сохраняет сообщение в формате TNEF. |
| [set_ClientSubmitTime](./set_clientsubmittime/) | Устанавливает дату и время отправки сообщения отправителем. |
| [set_DeliveryTime](./set_deliverytime/) | Устанавливает дату и время доставки сообщения. |
| [set_Headers](./set_headers/) | Получает заголовки транспортного сообщения |
| [set_ReadReceiptRequested](./set_readreceiptrequested/) | Устанавливает значение, указывающее, запрошено ли подтверждение о прочтении. |
| [set_ReplyTo](./set_replyto/) | Устанавливает имена получателей ответа. |
| [set_SenderEmailAddress](./set_senderemailaddress/) | Устанавливает адрес электронной почты отправителя сообщения. |
| [set_SenderName](./set_sendername/) | Устанавливает отображаемое имя отправителя сообщения. |
| [set_SenderSmtpAddress](./set_sendersmtpaddress/) | Устанавливает адрес электронной почты отправителя сообщения. |
| [set_SentRepresentingEmailAddress](./set_sentrepresentingemailaddress/) | Устанавливает адрес электронной почты для пользователя обмена сообщениями, представленного отправителем. |
| [set_SentRepresentingName](./set_sentrepresentingname/) | Устанавливает отображаемое имя для пользователя обмена сообщениями, представленного отправителем. |
| [SetDateInHeaders](./setdateinheaders/) |  |
| [SetProperty (3 overloads)](./setproperty/) | Устанавливает вложение. |
| [SetStringPropertyValue](./setstringpropertyvalue/) | Устанавливает значение строкового свойства. |
| [ToMailMessage](./tomailmessage/) | Создаёт экземпляр MailMessage из этого MapiMessage . |
| [ToMapiMessageItem](./tomapimessageitem/) | Преобразовать MapiMessage в объект IMapiMessageItem в зависимости от MessageClass. |
| [TrySetCodePageFromRtfBody](./trysetcodepagefromrtfbody/) | Пытается установить кодовую страницу из тела RTF. |
| [ConversionProgressEvent](./conversionprogressevent/) | Событие для уведомления пользователя о прогрессе конвертации/сохранения. |
| [emlBoundaries](./emlboundaries/) |  |

