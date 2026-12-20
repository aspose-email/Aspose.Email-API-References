---
title: "Aspose.Email"
second_title: "Aspose.Email для .NET справка по API"
description: "Основной API для создания, загрузки, конвертации и сохранения электронных сообщений в форматах EML, MSG, MHTML и HTML. Начните здесь"
type: docs
weight: 10
url: /ru/net/aspose.email/
---
Основной API для создания, загрузки, конвертации и сохранения электронных сообщений в форматах EML, MSG, MHTML и HTML. Начните здесь.

## Классы

| Класс | Описание |
| --- | --- |
| [AlternateView](./alternateview/) | Одно представление тела сообщения, например простой текст или HTML. Сообщение может содержать несколько представлений, и почтовый клиент отображает лучшее поддерживаемое им. |
| [AlternateViewCollection](./alternateviewcollection/) | Альтернативные представления сообщения. |
| [AlternateViewRemovedEventArgs](./alternateviewremovedeventargs/) | Предоставляет данные для события, возникающего при удалении альтернативного представления из сообщения. |
| [AsposeArgumentException](./asposeargumentexception/) | Исключение, которое выбрасывается, когда аргумент, переданный в метод, недействителен. |
| [AsposeArgumentNullException](./asposeargumentnullexception/) | Исключение, которое выбрасывается, когда `null` передаётся в метод, который его не принимает. |
| [AsposeArgumentOutOfRangeException](./asposeargumentoutofrangeexception/) | Исключение, которое выбрасывается, когда аргумент находится за пределами допустимого диапазона значений. |
| [AsposeBadServerResponceException](./asposebadserverresponceexception/) | Исключение, которое выбрасывается, когда сервер возвращает ответ, который клиент не может обработать. |
| [AsposeException](./asposeexception/) | Базовый класс исключений, выбрасываемых Aspose.Email. |
| [AsposeInvalidDataException](./asposeinvaliddataexception/) | Исключение, которое выбрасывается, когда данные находятся в недопустимом формате. |
| [AsposeInvalidEnumArgumentException](./asposeinvalidenumargumentexception/) | Исключение, которое выбрасывается, когда аргумент не является допустимым значением его перечисления. |
| [AsposeInvalidOperationException](./asposeinvalidoperationexception/) | Исключение, которое выбрасывается, когда вызов метода недействителен для текущего состояния объекта. |
| [AsposeNotSupportedException](./asposenotsupportedexception/) | Исключение, которое выбрасывается, когда метод или значение параметра не поддерживается, либо поток не поддерживает запрошенное чтение, перемещение или запись. |
| [Attachment](./attachment/) | Представляет вложение электронной почты, которое можно добавить к [`MailMessage`](../aspose.email/mailmessage/). Этот класс предоставляет функциональность для управления содержимым вложения, именем, типом содержимого, кодировкой и способом отображения. Он поддерживает различные типы вложений, включая обычные файлы, вложенные сообщения (message/rfc822) и сообщения в формате TNEF. |
| [AttachmentBase](./attachmentbase/) | Базовый класс вложений, альтернативных представлений и связанных ресурсов: часть MIME с её содержимым и заголовками. |
| [AttachmentCollection](./attachmentcollection/) | Вложения сообщения. |
| [BuildVersionInfo](./buildversioninfo/) | Предоставляет имя и версию продукта. |
| [ConversionProgressEventHandler](./conversionprogresseventhandler/) | Представляет метод, который обрабатывает события прогресса конвертации. |
| [ElementProcessingException](./elementprocessingexception/) | Исключение, фиксируемое, когда один элемент пакетной операции не удаётся, например, одно сообщение из набора не может быть получено; остальные элементы продолжают обрабатываться. |
| [EmlLoadOptions](./emlloadoptions/) | Предоставляет параметры для управления тем, как экземпляры [`MailMessage`](../aspose.email/mailmessage/) загружаются из формата EML. Этот класс позволяет настроить поведение загрузки для конкретных функций EML, таких как обработка вложений TNEF и сохранение встроенных сообщений. |
| [EmlSaveOptions](./emlsaveoptions/) | Предоставляет параметры для управления тем, как экземпляры [`MailMessage`](../aspose.email/mailmessage/) сохраняются в форматы EML и EMLX. Этот класс позволяет настроить поведение сохранения для таких функций, как сохранение формата встроенных сообщений, обработка TNEF, целостность подписанных сообщений и конфигурация шаблона границ. |
| [EmlValidationError](./emlvalidationerror/) | Ошибка, обнаруженная в MIME‑структуре сообщения. |
| [EmlValidationErrorCollection](./emlvalidationerrorcollection/) | Коллекция объектов [`EmlValidationError`](../aspose.email/emlvalidationerror/). |
| [EmlxLoadOptions](./emlxloadoptions/) | Предоставляет параметры для управления тем, как экземпляры [`MailMessage`](../aspose.email/mailmessage/) загружаются из формата EMLX. Этот класс наследуется от [`LoadOptions`](../aspose.email/loadoptions/) и специально разработан для формата файлов Apple Mail EMLX. |
| [ExchangeException](./exchangeexception/) | Исключение, которое выбрасывается, когда связь с Microsoft Exchange Server не удалась. |
| [FileCorruptedException](./filecorruptedexception/) | Исключение, которое выбрасывается, когда файл повреждён и не может быть прочитан. |
| [FileFormatInfo](./fileformatinfo/) | Информация о формате файла, обнаруженная с помощью `FileFormatUtil.DetectFileFormat`. |
| [FormatNotSupportedException](./formatnotsupportedexception/) | Исключение, которое выбрасывается, когда формат документа не распознан или не поддерживается. |
| [GlobalFormattingOptions](./globalformattingoptions/) | Форматы заголовков по умолчанию для каждого нового объекта [`HtmlSaveOptions`](../aspose.email/htmlsaveoptions/) и [`MhtSaveOptions`](../aspose.email/mhtsaveoptions/). |
| [GoogleClientException](./googleclientexception/) | Исключение, которое выбрасывается, когда запрос к сервису Google не удался. |
| [HeadersFormattingOptions](./headersformattingoptions/) | Базовый класс параметров сохранения сообщения в HTML или MHTML: как форматируются заголовки, какие из них отображаются и как визуализируются встроенные ресурсы. |
| [HeaderType](./headertype/) | Определяет стандартный заголовок интернет‑сообщения, такой как `From`, `Subject` или `Content-Type`. |
| [HtmlLoadOptions](./htmlloadoptions/) | Предоставляет параметры для управления тем, как экземпляры [`MailMessage`](../aspose.email/mailmessage/) загружаются из формата HTML. Этот класс позволяет указать пути к ресурсам и контролировать создание представлений в виде простого текста при преобразовании HTML‑сообщений в объекты MailMessage. |
| [HtmlSaveOptions](./htmlsaveoptions/) | Предоставляет параметры для управления тем, как экземпляры [`MailMessage`](../aspose.email/mailmessage/) сохраняются в формат HTML. Этот класс позволяет настроить форматирование HTML‑вывода, режимы визуализации ресурсов и поведение кодирования при преобразовании электронных сообщений в HTML‑файлы. |
| [HyperlinkRenderingCallback](./hyperlinkrenderingcallback/) | Представляет метод, который отображает гиперссылку тела HTML в виде текста, для [`GetHtmlBodyText`](../aspose.email/mailmessage/gethtmlbodytext/). |
| [ImapException](./imapexception/) | Исключение, которое выбрасывается, когда клиент IMAP не может завершить операцию. |
| [License](./license/) | Предоставляет методы для лицензирования компонента. |
| [LinkedResource](./linkedresource/) | Представляет встроенный ресурс (например, изображение или файл), который может быть ссылкой из [`AlternateView`](../aspose.email/alternateview/) в электронном сообщении. Связанные ресурсы обычно используются для встраивания изображений, шрифтов или других ресурсов непосредственно в HTML‑содержимое письма с помощью ссылок Content‑ID. |
| [LinkedResourceCollection](./linkedresourcecollection/) | Ресурсы, встроенные в альтернативный просмотр или сообщение. |
| [LinkedResourceRemovedEventArgs](./linkedresourceremovedeventargs/) | Предоставляет данные для события, которое вызывается, когда связанный ресурс удаляется из сообщения. |
| [LoadOptions](./loadoptions/) | Служит абстрактным базовым классом для параметров, специфичных для формата, при загрузке [`MailMessage`](../aspose.email/mailmessage/) из различных форматов электронной почты (EML, EMLX, HTML, MHTML и т.д.). Этот класс предоставляет общие свойства конфигурации, такие как кодировка текста, сохранение формата встроенных сообщений и обработка подписей. |
| [MailAddress](./mailaddress/) | Представляет адрес электронной почты с поддержкой отображаемых имён, кодирования и разбора адреса. Этот класс предоставляет функциональность для работы с адресами электронной почты в сообщениях, включая свойства для отображаемого имени, имени пользователя, хоста и исходного адреса. Он поддерживает корректное кодирование международных символов в отображаемых именах и проверяет адреса электронной почты в соответствии со стандартами SMTP. |
| [MailAddressCollection](./mailaddresscollection/) | Список адресов электронной почты, например получателей сообщения. |
| [MailboxInfo](./mailboxinfo/) | Идентифицирует сообщение в почтовом ящике на сервере. |
| [MailException](./mailexception/) | Исключение, которое выбрасывается, когда сообщение электронной почты не может быть обработано. |
| [MailMessage](./mailmessage/) | Представляет сообщение электронной почты: его заголовки, тело, вложения и получателей. Загружайте его из или сохраняйте в форматы EML, MSG, MHTML, HTML и другие, а также отправляйте с помощью почтовых клиентов. |
| [MailMessageCollection](./mailmessagecollection/) | Коллекция объектов [`MailMessage`](../aspose.email/mailmessage/). |
| [MailMessageSaveType](./mailmessagesavetype/) | Определяет форматы, в которые сообщение может быть сохранено. Передайте один в [`CreateSaveOptions`](../aspose.email/saveoptions/createsaveoptions/), чтобы получить параметры для этого формата. |
| [MessageAcceptanceCallback](./messageacceptancecallback/) | Представляет метод, который определяет, включено ли сообщение в конвертацию. |
| [MessageFormat](./messageformat/) | Определяет форматы, из которых сообщение может быть загружено. |
| [Metered](./metered/) | Лицензирует продукт с помощью измеряемого (pay-per-use) ключа и сообщает о потреблении. |
| [MhtmlLoadOptions](./mhtmlloadoptions/) | Предоставляет параметры для управления тем, как экземпляры [`MailMessage`](../aspose.email/mailmessage/) загружаются из формата MHTML. Этот класс позволяет настраивать поведение загрузки файлов MHTML (MIME HTML), особенно для обработки вложений TNEF, которые могут быть встроены в сообщение. |
| [MhtSaveOptions](./mhtsaveoptions/) | Предоставляет параметры для управления тем, как экземпляры [`MailMessage`](../aspose.email/mailmessage/) сохраняются в формат MHTML. Этот класс позволяет настраивать форматирование вывода MHTML, обработку вложений, сохранение заголовков и поведение рендеринга ресурсов при конвертации сообщений электронной почты в файлы MHTML (MIME HTML). |
| [MhtTemplateName](./mhttemplatename/) | Имена заголовков, которые могут быть отрисованы при сохранении сообщения в HTML или MHTML. |
| [MsgLoadOptions](./msgloadoptions/) | Предоставляет параметры для управления тем, как экземпляры [`MailMessage`](../aspose.email/mailmessage/) загружаются из формата MSG. Этот класс позволяет настраивать поведение загрузки файлов Outlook MSG, включая обработку вложений TNEF, сохранение тела RTF, сохранение адресов электронной почты и настройку таймаутов. |
| [MsgSaveOptions](./msgsaveoptions/) | Параметры сохранения [`MailMessage`](../aspose.email/mailmessage/) в формат Outlook MSG с ANSI или Unicode строками, либо в шаблон Outlook (OFT). |
| [ObjectIdentifier](./objectidentifier/) | Идентификаторы объекта на серверах, откуда он пришёл. |
| [Pop3Exception](./pop3exception/) | Исключение, которое выбрасывается, когда POP3‑клиент не может завершить операцию. |
| [ProgressEventHandlerInfo](./progresseventhandlerinfo/) | Информация о прогрессе конвертации, передаваемая в [`ConversionProgressEventHandler`](../aspose.email/conversionprogresseventhandler/). |
| [ReferenceAttachment](./referenceattachment/) | Вложение, представляющее собой ссылку на файл в облачном хранилище, например OneDrive, вместо самого файла. |
| [ResourceHtmlRenderingEventArgs](./resourcehtmlrenderingeventargs/) | Предоставляет данные для события [`ResourceHtmlRendering`](../aspose.email/headersformattingoptions/resourcehtmlrendering/): что отрисовывать для вложения в HTML. |
| [SaveOptions](./saveoptions/) | Служит абстрактным базовым классом для параметров, специфичных для формата, при сохранении [`MailMessage`](../aspose.email/mailmessage/) в различные форматы электронной почты (EML, EMLX, MSG, MHTML, HTML и т.д.). Этот класс предоставляет общие свойства конфигурации, такие как пользовательские обработчики прогресса и настройка типа сохранения. |
| [SecureEmailManager](./secureemailmanager/) | Предоставляет методы для работы с защищёнными письмами, включая операции подписи и шифрования S/MIME. Этот класс позволяет проверять цифровые подписи, расшифровывать сообщения и подписывать письма с использованием сертификатов X.509 и стандартов PKCS#7/CMS. |
| [SignatureOptions](./signatureoptions/) | Параметры подписи сообщения. |
| [SmimeResult](./smimeresult/) | Результат проверки подписи сообщения. |
| [SmtpException](./smtpexception/) | Исключение, которое выбрасывается, когда SMTP‑клиент не может завершить операцию. |
| [SSPIException](./sspiexception/) | Исключение, которое выбрасывается, когда интегрированная аутентификация Windows (SSPI) не удаётся. |
| [TimeoutException](./timeoutexception/) | Исключение, которое выбрасывается, когда операция не завершается в отведённое время. |
| [TnefLoadOptions](./tnefloadoptions/) | Предоставляет параметры для управления тем, как экземпляры [`MailMessage`](../aspose.email/mailmessage/) загружаются из формата TNEF (Transport Neutral Encapsulation Format). Этот класс используется в основном для обработки вложений TNEF Microsoft Outlook (winmail.dat), которые могут содержать форматирование богатого текста и встроенные объекты. |
## Интерфейсы

| Интерфейс | Описание |
| --- | --- |
| [IAttachment](./iattachment/) | Общий интерфейс вложений. |
| [IMailAddress](./imailaddress/) | Общий интерфейс адресов электронной почты. |
| [IMessage](./imessage/) | Общий интерфейс сообщений. |
| [IMessageFormatter](./imessageformatter/) | Форматирует сообщение, например, записывая его заголовки в тело перед сохранением. |
| [IPreferredTextEncodingProvider](./ipreferredtextencodingprovider/) | Объект с предпочтительной кодировкой текста, используемый для его текста, когда другая кодировка не указана. |
## Перечисление

| Перечисление | Описание |
| --- | --- |
| [AttachmentPermissionType](./attachmentpermissiontype/) | Определяет, кто может просматривать или редактировать файл облачного (ссылочного) вложения. |
| [AttachmentProviderType](./attachmentprovidertype/) | Определяет облачную службу хранения, содержащую файл ссылочного вложения. |
| [ContactFieldsSet](./contactfieldsset/) | Определяет группы полей контакта, записываемые при сохранении контакта в MHTML. Значения могут быть объединены. |
| [DeliveryNotificationOptions](./deliverynotificationoptions/) | Определяет, когда SMTP‑сервер отправляет уведомление о статусе доставки отправителю. Значения могут быть объединены. |
| [EmlValidationErrorType](./emlvalidationerrortype/) | Определяет типы ошибок в MIME‑структуре сообщения. |
| [FileCompatibilityMode](./filecompatibilitymode/) | Определяет преобразования, применяемые при загрузке или сохранении сообщения. Значения могут быть объединены. |
| [FileFormatType](./fileformattype/) | Определяет форматы файлов, которые могут быть обнаружены. |
| [HtmlFormatOptions](./htmlformatoptions/) | Определяет параметры сохранения сообщения в HTML. Значения могут быть объединены. |
| [MailPriority](./mailpriority/) | Определяет приоритеты сообщения. |
| [MailSensitivity](./mailsensitivity/) | Определяет конфиденциальность сообщения. |
| [MhtFormatOptions](./mhtformatoptions/) | Определяет параметры сохранения сообщения в MHTML. Значения могут быть объединены. |
| [ParticipationStatus](./participationstatus/) | Определяет ответы участника на запрос встречи. |
| [ProgressEventType](./progresseventtype/) | Определяет этапы преобразования, сообщаемые обработчику прогресса. |
| [ResourceRenderingMode](./resourcerenderingmode/) | Определяет, как вложения и другие ресурсы отображаются в HTML. |


