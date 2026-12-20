---
title: "Класс MapiMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiMessage. Представляет сообщение Outlook, содержимое файла MSG."
type: docs
weight: 17410
url: /ru/net/aspose.email.mapi/mapimessage/
---
## MapiMessage class

Представляет сообщение Outlook: содержимое файла MSG.

```csharp
public sealed class MapiMessage : MapiMessageItemBase
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiMessage](mapimessage/#constructor)() | Инициализирует новый экземпляр класса `MapiMessage`: пустое сообщение. |
| [MapiMessage](mapimessage/#constructor_1)(OutlookMessageFormat) | Инициализирует новый экземпляр класса `MapiMessage`: пустое сообщение в указанном формате. |
| [MapiMessage](mapimessage/#constructor_2)(string, string, string, string) | Инициализирует новый экземпляр класса `MapiMessage` с отправителем, получателями, темой и телом сообщения в формате Unicode. |
| [MapiMessage](mapimessage/#constructor_3)(string, string, string, string, OutlookMessageFormat) | Инициализирует новый экземпляр класса `MapiMessage` с отправителем, получателями, темой и телом сообщения в указанном формате. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Attachments](../../aspose.email.mapi/mapimessageitembase/attachments/) { get; } | Получает вложения элемента. |
| [Billing](../../aspose.email.mapi/mapimessageitembase/billing/) { get; set; } | Получает или задает информацию о выставлении счета для элемента. |
| [Body](../../aspose.email.mapi/mapimessageitembase/body/) { get; set; } | Получает или задает тело элемента в виде простого текста. |
| [BodyHtml](../../aspose.email.mapi/mapimessageitembase/bodyhtml/) { get; } | Получает тело элемента в виде HTML, преобразованное из [`BodyRtf`](../mapimessageitembase/bodyrtf/); пустая строка, если нет RTF‑тела. |
| [BodyRtf](../../aspose.email.mapi/mapimessageitembase/bodyrtf/) { get; set; } | Получает или задает тело элемента в формате RTF. |
| [BodyType](../../aspose.email.mapi/mapimessageitembase/bodytype/) { get; } | Получает формат тела: обычный текст, HTML или RTF. |
| [Categories](../../aspose.email.mapi/mapimessageitembase/categories/) { get; set; } | Получает или задает категории элемента. |
| [ClientSubmitTime](../../aspose.email.mapi/mapimessage/clientsubmittime/) { get; set; } | Получает или задает дату и время отправки сообщения отправителем. |
| virtual [CodePage](../../aspose.email.mapi/mapipropertycontainer/codepage/) { get; } | Получает кодовую страницу ANSI‑строк объекта. |
| [Companies](../../aspose.email.mapi/mapimessageitembase/companies/) { get; set; } | Получает или задает названия компаний, связанных с элементом. |
| [ConversationTopic](../../aspose.email.mapi/mapimessage/conversationtopic/) { get; } | Получает тему беседы, к которой относится сообщение: тему первого сообщения без префиксов. |
| [DeliveryTime](../../aspose.email.mapi/mapimessage/deliverytime/) { get; set; } | Получает или задает дату и время доставки сообщения. |
| [DisplayBcc](../../aspose.email.mapi/mapimessage/displaybcc/) { get; } | Получает отображаемые имена получателей BCC, разделённые точкой с запятой (`;`). |
| [DisplayCc](../../aspose.email.mapi/mapimessage/displaycc/) { get; } | Получает отображаемые имена получателей CC, разделённые точкой с запятой (`;`). |
| [DisplayName](../../aspose.email.mapi/mapimessage/displayname/) { get; } | Получает отображаемое имя сообщения. |
| [DisplayNamePrefix](../../aspose.email.mapi/mapimessage/displaynameprefix/) { get; } | Получает префикс отображаемого имени, например титул. |
| [DisplayTo](../../aspose.email.mapi/mapimessage/displayto/) { get; } | Получает отображаемые имена получателей To, разделённые точкой с запятой (`;`). |
| [Flags](../../aspose.email.mapi/mapimessage/flags/) { get; } | Получает флаги сообщения, такие как прочитано, неотправлено или наличие вложений. |
| [Headers](../../aspose.email.mapi/mapimessage/headers/) { get; set; } | Получает или задает заголовки Internet сообщения. |
| [InternetMessageId](../../aspose.email.mapi/mapimessage/internetmessageid/) { get; } | Получает `Message-ID` сообщения. |
| [IsEncrypted](../../aspose.email.mapi/mapimessage/isencrypted/) { get; } | Получает значение, указывающее, зашифровано ли сообщение (S/MIME). |
| [IsSigned](../../aspose.email.mapi/mapimessage/issigned/) { get; } | Получает значение, указывающее, подписано ли сообщение цифровой подписью. |
| [IsTemplate](../../aspose.email.mapi/mapimessage/istemplate/) { get; } | Получает значение, указывающее, является ли сообщение шаблоном Outlook (.oft). |
| virtual [ItemId](../../aspose.email.mapi/mapimessageitembase/itemid/) { get; } | Получает идентификатор элемента на почтовом сервере для элементов, полученных с сервера; `null` в остальных случаях. |
| [MessageClass](../../aspose.email.mapi/mapimessageitembase/messageclass/) { get; set; } | Получает или задает класс сообщения элемента, например `IPM.Note` для электронного письма. Класс определяет тип элемента. |
| [MessageFormat](../../aspose.email.mapi/mapimessage/messageformat/) { get; } | Получает формат сообщения: Unicode или ANSI. |
| [Mileage](../../aspose.email.mapi/mapimessageitembase/mileage/) { get; set; } | Получает или задает информацию о пробеге элемента. |
| [NamedProperties](../../aspose.email.mapi/mapimessageitembase/namedproperties/) { get; } | Получает именованные свойства элемента. |
| [NamedPropertyMapping](../../aspose.email.mapi/mapimessageitembase/namedpropertymapping/) { get; } | Получает сопоставление между именованными свойствами и тегами, под которыми они хранятся. |
| [NormalizedSubject](../../aspose.email.mapi/mapimessage/normalizedsubject/) { get; } | Получает тему без её префикса, например `RE:`. |
| virtual [Properties](../../aspose.email.mapi/mapipropertycontainer/properties/) { get; } | Получает все свойства объекта. |
| [PropertyStream](../../aspose.email.mapi/mapimessageitembase/propertystream/) { get; } | Получает поток свойств элемента. |
| [ReadReceiptRequested](../../aspose.email.mapi/mapimessage/readreceiptrequested/) { get; set; } | Получает или задает значение, указывающее, запрашивается ли подтверждение о прочтении. |
| [Recipients](../../aspose.email.mapi/mapimessageitembase/recipients/) { get; set; } | Получает или задает получателей элемента. |
| [ReplyTo](../../aspose.email.mapi/mapimessage/replyto/) { get; set; } | Получает или задает адреса, на которые отправляются ответы, разделённые точкой с запятой (`;`). |
| [SenderAddressType](../../aspose.email.mapi/mapimessage/senderaddresstype/) { get; } | Получает тип адреса отправителя, например `SMTP` или `EX`. |
| [SenderEmailAddress](../../aspose.email.mapi/mapimessage/senderemailaddress/) { get; set; } | Получает или задает адрес электронной почты отправителя сообщения. |
| [SenderName](../../aspose.email.mapi/mapimessage/sendername/) { get; set; } | Получает или задает отображаемое имя отправителя сообщения. |
| [SenderSmtpAddress](../../aspose.email.mapi/mapimessage/sendersmtpaddress/) { get; set; } | Получает или задает SMTP-адрес отправителя. |
| [Sensitivity](../../aspose.email.mapi/mapimessageitembase/sensitivity/) { get; set; } | Получает или задает чувствительность элемента: normal, personal, private или confidential. |
| [SentRepresentingAddressType](../../aspose.email.mapi/mapimessage/sentrepresentingaddresstype/) { get; } | Получает тип адреса пользователя, от имени которого было отправлено сообщение. |
| [SentRepresentingEmailAddress](../../aspose.email.mapi/mapimessage/sentrepresentingemailaddress/) { get; set; } | Получает или задает адрес электронной почты пользователя, от имени которого было отправлено сообщение. |
| [SentRepresentingName](../../aspose.email.mapi/mapimessage/sentrepresentingname/) { get; set; } | Получает или задает отображаемое имя пользователя, от имени которого было отправлено сообщение. |
| [SentRepresentingSmtpAddress](../../aspose.email.mapi/mapimessage/sentrepresentingsmtpaddress/) { get; } | Получает SMTP-адрес пользователя, от имени которого было отправлено сообщение. |
| [Subject](../../aspose.email.mapi/mapimessageitembase/subject/) { get; set; } | Получает или задает тему сообщения. |
| [SubjectPrefix](../../aspose.email.mapi/mapimessageitembase/subjectprefix/) { get; } | Получает префикс темы, например `RE: ` или `FW: `. |
| [SubStorages](../../aspose.email.mapi/mapimessageitembase/substorages/) { get; } | Получает подхранилища элемента. |
| [SupportedType](../../aspose.email.mapi/mapimessageitembase/supportedtype/) { get; } | Получает тип элемента, определяемый его классом сообщения. |
| [TransportMessageHeaders](../../aspose.email.mapi/mapimessage/transportmessageheaders/) { get; } | Получает заголовки Internet сообщения в виде одной строки. |

## Методы

| Имя | Описание |
| --- | --- |
| static [FromMailMessage](../../aspose.email.mapi/mapimessage/frommailmessage/#frommailmessage)(MailMessage) | Создаёт сообщение из [`MailMessage`](../../aspose.email/mailmessage/). |
| static [FromMailMessage](../../aspose.email.mapi/mapimessage/frommailmessage/#frommailmessage_2)(Stream) | Создаёт сообщение из потока в формате EML. |
| static [FromMailMessage](../../aspose.email.mapi/mapimessage/frommailmessage/#frommailmessage_3)(string) | Создаёт сообщение из файла EML. |
| static [FromMailMessage](../../aspose.email.mapi/mapimessage/frommailmessage/#frommailmessage_1)(MailMessage, MapiConversionOptions) | Создаёт сообщение из [`MailMessage`](../../aspose.email/mailmessage/) с указанными параметрами. |
| static [FromProperties](../../aspose.email.mapi/mapimessage/fromproperties/)(MapiPropertyCollection) | Создаёт сообщение из коллекции свойств MAPI. |
| static [Load](../../aspose.email.mapi/mapimessage/load/#load)(Stream) | Загружает сообщение из потока. |
| static [Load](../../aspose.email.mapi/mapimessage/load/#load_2)(string) | Загружает сообщение из файла. |
| static [Load](../../aspose.email.mapi/mapimessage/load/#load_1)(Stream, LoadOptions) | Загружает сообщение из потока с указанными параметрами. |
| static [Load](../../aspose.email.mapi/mapimessage/load/#load_3)(string, LoadOptions) | Загружает сообщение из файла с указанными параметрами. |
| static [LoadFromTnef](../../aspose.email.mapi/mapimessage/loadfromtnef/#loadfromtnef)(Stream) | Загружает сообщение из потока в формате TNEF (содержимое вложения winmail.dat). |
| static [LoadFromTnef](../../aspose.email.mapi/mapimessage/loadfromtnef/#loadfromtnef_1)(string) | Загружает сообщение из файла в формате TNEF, например winmail.dat. |
| [AddCustomProperty](../../aspose.email.mapi/mapimessage/addcustomproperty/#addcustomproperty)(MapiProperty, string) | Добавляет пользовательское именованное свойство со строковым именем. |
| [AddCustomProperty](../../aspose.email.mapi/mapimessage/addcustomproperty/#addcustomproperty_1)(MapiPropertyType, byte[], string) | Добавляет пользовательское именованное свойство со строковым именем. |
| [CheckBounced](../../aspose.email.mapi/mapimessage/checkbounced/)() | Проверяет, является ли сообщение отклонением (отчетом о недоставке), и, если да, почему оно было отклонено. |
| [CheckSignature](../../aspose.email.mapi/mapimessage/checksignature/)() | Проверяет цифровую подпись сообщения. |
| [Clone](../../aspose.email.mapi/mapimessage/clone/)() | Создает копию сообщения. |
| [Decrypt](../../aspose.email.mapi/mapimessage/decrypt/#decrypt)() | Расшифровывает сообщение с помощью сертификата, найденного в хранилище сертификатов. |
| [Decrypt](../../aspose.email.mapi/mapimessage/decrypt/#decrypt_1)(X509Certificate2) | Расшифровывает сообщение с использованием указанного сертификата. |
| virtual [Dispose](../../aspose.email.mapi/mapimessageitembase/dispose/)() | Освобождает ресурсы, используемые элементом. |
| [GetCustomProperties](../../aspose.email.mapi/mapimessage/getcustomproperties/)() | Получает пользовательские именованные свойства сообщения. |
| override [GetProperty](../../aspose.email.mapi/mapimessageitembase/getproperty/)(PropertyDescriptor) | Получает MAPI‑свойство элемента по его дескриптору. |
| [GetPropertyBoolean](../../aspose.email.mapi/mapipropertycontainer/getpropertyboolean/)(long) | Получает значение свойства как Boolean. |
| [GetPropertyBytes](../../aspose.email.mapi/mapipropertycontainer/getpropertybytes/)(long) | Получает значение свойства как массив байтов. |
| [GetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/getpropertydatetime/)(long) | Получает значение свойства как дату и время. |
| [GetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/getpropertyint32/)(long) | Получает значение свойства как 32‑битное целое число. |
| [GetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/getpropertylong/)(long) | Получает значение свойства как 64‑битное целое число. |
| [GetPropertyShort](../../aspose.email.mapi/mapipropertycontainer/getpropertyshort/)(long) | Получает значение свойства как 16‑битное целое число. |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long) | Получает значение свойства как строку. |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long, int) | Получает значение свойства как строку, декодируя ANSI‑строку с указанной кодовой страницей. |
| [IsStoreUnicodeOk](../../aspose.email.mapi/mapipropertycontainer/isstoreunicodeok/)() | Определяет, хранятся ли строковые свойства объекта в Unicode. |
| [RemoveProperty](../../aspose.email.mapi/mapimessageitembase/removeproperty/)(long) | Удаляет свойство из элемента, включая его сопоставление именованных свойств. |
| [RemoveSignature](../../aspose.email.mapi/mapimessage/removesignature/)() | Возвращает копию подписанного сообщения без подписи. |
| [Save](../../aspose.email.mapi/mapimessage/save/#save)(Stream) | Сохраняет сообщение в поток в формате MSG. |
| [Save](../../aspose.email.mapi/mapimessage/save/#save_2)(string) | Сохраняет сообщение в файл в формате MSG. |
| [Save](../../aspose.email.mapi/mapimessage/save/#save_1)(Stream, SaveOptions) | Сохраняет сообщение в поток в формате, выбранном параметрами, например MSG, OFT, EML, EMLX, HTML или MHTML. |
| [Save](../../aspose.email.mapi/mapimessage/save/#save_3)(string, SaveOptions) | Сохраняет сообщение в файл в формате, выбранном параметрами, например MSG, OFT, EML, EMLX, HTML или MHTML. |
| [SaveAsTnef](../../aspose.email.mapi/mapimessage/saveastnef/#saveastnef)(Stream) | Сохраняет сообщение в поток в формате TNEF (формат winmail.dat). |
| [SaveAsTnef](../../aspose.email.mapi/mapimessage/saveastnef/#saveastnef_1)(string) | Сохраняет сообщение в файл в формате TNEF (формат winmail.dat). |
| [SaveAsync](../../aspose.email.mapi/mapimessage/saveasync/#saveasync_1)(Stream, CancellationToken) | Сохраняет этот `MapiMessage` в указанный поток асинхронно. |
| [SaveAsync](../../aspose.email.mapi/mapimessage/saveasync/#saveasync_3)(string, CancellationToken) | Сохраняет этот `MapiMessage` в указанный файл асинхронно. |
| [SaveAsync](../../aspose.email.mapi/mapimessage/saveasync/#saveasync)(Stream, SaveOptions, CancellationToken) | Сохраняет этот `MapiMessage` в указанный поток с заданными параметрами асинхронно. |
| [SaveAsync](../../aspose.email.mapi/mapimessage/saveasync/#saveasync_2)(string, SaveOptions, CancellationToken) | Сохраняет этот `MapiMessage` в указанный файл с заданными параметрами асинхронно. |
| virtual [SetBodyContent](../../aspose.email.mapi/mapimessageitembase/setbodycontent/)(string, BodyContentType) | Устанавливает тело элемента в указанном формате. |
| virtual [SetBodyContent](../../aspose.email.mapi/mapimessageitembase/setbodycontent/)(string, BodyContentType, bool) | Устанавливает тело элемента в указанном формате, при необходимости сжимая его. |
| [SetBodyRtf](../../aspose.email.mapi/mapimessageitembase/setbodyrtf/)(string, bool) | Устанавливает тело элемента в формате RTF, при необходимости сжимая его. |
| [SetMessageFlags](../../aspose.email.mapi/mapimessageitembase/setmessageflags/)(MapiMessageFlags) | Устанавливает флаги сообщения, такие как прочитано или неотправлено. |
| virtual [SetProperty](../../aspose.email.mapi/mapipropertycontainer/setproperty/)(MapiProperty) | Добавляет свойство или заменяет свойство с тем же тегом. |
| override [SetProperty](../../aspose.email.mapi/mapimessageitembase/setproperty/)(PropertyDescriptor, object) | Устанавливает значение свойства MAPI элемента. |
| [SetStringPropertyValue](../../aspose.email.mapi/mapimessage/setstringpropertyvalue/)(long, string) | Устанавливает значение строкового свойства в строковом формате сообщения (Unicode или ANSI). |
| [ToMailMessage](../../aspose.email.mapi/mapimessage/tomailmessage/)(MailConversionOptions) | Преобразует сообщение в [`MailMessage`](../../aspose.email/mailmessage/) с указанными параметрами. |
| [ToMapiMessageItem](../../aspose.email.mapi/mapimessage/tomapimessageitem/)() | Преобразует сообщение в класс элемента, соответствующий его классу сообщения, например [`MapiContact`](../mapicontact/) для `IPM.Contact`. |
| [TryGetPropertyData](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydata/)(long) | Получает значение свойства как массив байтов. |
| [TryGetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydatetime/)(long, ref DateTime) | Получает значение свойства как дату и время, если свойство существует. |
| [TryGetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/trygetpropertyint32/)(long, ref int) | Получает значение свойства как 32‑битное целое число, если свойство существует. |
| [TryGetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/trygetpropertylong/)(long, ref long) | Получает значение свойства как 64‑битное целое число, если свойство существует. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long) | Получает значение свойства как строку. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, int) | Получает значение свойства как строку, декодируя ANSI‑строку с указанной кодовой страницей. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string) | Получает значение свойства как строку, если свойство существует. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string, int) | Получает значение свойства как строку, если свойство существует, декодируя ANSI‑строку с указанной кодовой страницей. |
| static [DestroyAttachments](../../aspose.email.mapi/mapimessage/destroyattachments/)(string) | Удаляет все вложения из файла MSG и перезаписывает файл. Вложения не читаются, что быстрее, чем [`RemoveAttachments`](./removeattachments/). |
| static [IsMsgFormat](../../aspose.email.mapi/mapimessage/ismsgformat/#ismsgformat)(Stream) | Определяет, содержит ли поток сообщение в формате MSG. |
| static [IsMsgFormat](../../aspose.email.mapi/mapimessage/ismsgformat/#ismsgformat_1)(string) | Определяет, является ли файл форматом MSG. |
| static [LoadAsync](../../aspose.email.mapi/mapimessage/loadasync/#loadasync_1)(Stream, CancellationToken) | Загружает `MapiMessage` из указанного потока асинхронно. |
| static [LoadAsync](../../aspose.email.mapi/mapimessage/loadasync/#loadasync_3)(string, CancellationToken) | Загружает `MapiMessage` из указанного файла асинхронно. |
| static [LoadAsync](../../aspose.email.mapi/mapimessage/loadasync/#loadasync)(Stream, LoadOptions, CancellationToken) | Загружает `MapiMessage` из указанного потока с заданными параметрами асинхронно. |
| static [LoadAsync](../../aspose.email.mapi/mapimessage/loadasync/#loadasync_2)(string, LoadOptions, CancellationToken) | Загружает `MapiMessage` из указанного файла с заданными параметрами асинхронно. |
| static [RemoveAttachments](../../aspose.email.mapi/mapimessage/removeattachments/)(string) | Удаляет все вложения из файла MSG, перезаписывает файл и возвращает удалённые вложения. |

## Замечания

Загрузите сообщение с помощью [`Load`](./load/), создайте его с помощью конструктора или из [`MailMessage`](../../aspose.email/mailmessage/) с помощью [`FromMailMessage`](./frommailmessage/), и сохраните его с помощью [`Save`](./save/). Другие элементы Outlook, хранящиеся в файлах MSG — контакты, встречи, задачи и т.д. — также загружаются как `MapiMessage`; [`ToMapiMessageItem`](./tomapimessageitem/) преобразует их в соответствующий класс.

## Примеры

Следующий пример демонстрирует, как читать файлы сообщений Outlook.

[C#]

```csharp
//Откройте файлы сообщений Outlook
MapiMessage msg = MapiMessage.Load(@"c:\outlookmessage.msg");

/read subject
onsole.WriteLine("Subject:" + msg.Subject);

/sender name
onsole.WriteLine("From:" + msg.SenderName);

/message body
onsole.WriteLine("Body:" + msg.Body);

/Attachments
oreach(MapiAttachment att in msg.Attachments)

   Console.WriteLine("Attachment Name:"+att.FileName);
   att.Save(att.FileName);
    
```

[Visual Basic]

```csharp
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

### См. также

* class [MapiMessageItemBase](../mapimessageitembase/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


